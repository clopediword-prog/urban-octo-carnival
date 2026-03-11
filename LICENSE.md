-- ==================== FONCTIONS & TRIGGERS ====================
-- Notifications automatiques pour Vortex Social

-- 1️⃣ Fonction pour mettre à jour automatiquement updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Appliquer le trigger sur posts
CREATE TRIGGER update_posts_modtime 
BEFORE UPDATE ON posts 
FOR EACH ROW 
EXECUTE PROCEDURE update_updated_at_column();

-- Appliquer le trigger sur friendships
CREATE TRIGGER update_friendships_modtime 
BEFORE UPDATE ON friendships 
FOR EACH ROW 
EXECUTE PROCEDURE update_updated_at_column();

---
--- 2️⃣ NOTIFICATIONS POUR LES LIKES
---

CREATE OR REPLACE FUNCTION notify_post_like()
RETURNS TRIGGER AS $$
BEGIN
    -- On n'envoie pas de notification si l'utilisateur like son propre post
    IF (SELECT user_id FROM posts WHERE id = NEW.post_id) != NEW.user_id THEN
        INSERT INTO notifications (user_id, actor_id, notification_type, related_post_id)
        VALUES (
            (SELECT user_id FROM posts WHERE id = NEW.post_id),
            NEW.user_id,
            'like',
            NEW.post_id
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_after_like
AFTER INSERT ON likes
FOR EACH ROW 
EXECUTE PROCEDURE notify_post_like();

-- Supprimer les notifications quand on retire un like
CREATE OR REPLACE FUNCTION remove_like_notification()
RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM notifications 
    WHERE user_id = (SELECT user_id FROM posts WHERE id = OLD.post_id)
      AND actor_id = OLD.user_id
      AND notification_type = 'like'
      AND related_post_id = OLD.post_id;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_delete_like_notification
AFTER DELETE ON likes
FOR EACH ROW 
EXECUTE PROCEDURE remove_like_notification();

---
--- 3️⃣ NOTIFICATIONS POUR LES COMMENTAIRES
---

CREATE OR REPLACE FUNCTION notify_post_comment()
RETURNS TRIGGER AS $$
BEGIN
    -- On n'envoie pas de notification si l'utilisateur commente son propre post
    IF (SELECT user_id FROM posts WHERE id = NEW.post_id) != NEW.user_id THEN
        INSERT INTO notifications (user_id, actor_id, notification_type, related_post_id, related_comment_id)
        VALUES (
            (SELECT user_id FROM posts WHERE id = NEW.post_id),
            NEW.user_id,
            'comment',
            NEW.post_id,
            NEW.id
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_after_comment
AFTER INSERT ON comments
FOR EACH ROW 
EXECUTE PROCEDURE notify_post_comment();

-- Supprimer les notifications quand on supprime un commentaire
CREATE OR REPLACE FUNCTION remove_comment_notification()
RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM notifications 
    WHERE related_comment_id = OLD.id
      AND notification_type = 'comment';
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_delete_comment_notification
BEFORE DELETE ON comments
FOR EACH ROW 
EXECUTE PROCEDURE remove_comment_notification();

---
--- 4️⃣ NOTIFICATIONS POUR LES DEMANDES D'AMITIÉ
---

CREATE OR REPLACE FUNCTION notify_friend_request()
RETURNS TRIGGER AS $$
BEGIN
    -- Créer une notification pour la demande d'amitié
    IF NEW.status = 'pending' THEN
        INSERT INTO notifications (user_id, actor_id, notification_type)
        VALUES (
            NEW.user_id_2,
            NEW.user_id_1,
            'follow'
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_after_friend_request
AFTER INSERT ON friendships
FOR EACH ROW 
EXECUTE PROCEDURE notify_friend_request();

-- Supprimer les notifications quand on refuse une demande d'amitié
CREATE OR REPLACE FUNCTION remove_friend_request_notification()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'declined' OR NEW.status = 'blocked' THEN
        DELETE FROM notifications 
        WHERE user_id = NEW.user_id_2
          AND actor_id = NEW.user_id_1
          AND notification_type = 'follow';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_decline_friend_request_notification
AFTER UPDATE ON friendships
FOR EACH ROW 
EXECUTE PROCEDURE remove_friend_request_notification();

---
--- 5️⃣ MISE À JOUR DU DERNIER LOGIN
---

CREATE OR REPLACE FUNCTION update_last_login()
RETURNS TRIGGER AS $$
BEGIN
    NEW.last_login = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Ce trigger sera appliqué manuellement dans l'app lors de la connexion
-- pour éviter les mises à jour constantes

---
--- 6️⃣ FONCTION DE NETTOYAGE - SUPPRIMER LES NOTIFICATIONS ANCIENNES
---

CREATE OR REPLACE FUNCTION cleanup_old_notifications()
RETURNS void AS $$
BEGIN
    DELETE FROM notifications 
    WHERE created_at < CURRENT_TIMESTAMP - INTERVAL '30 days'
      AND is_read = TRUE;
    RAISE NOTICE 'Nettoyage des anciennes notifications effectué';
END;
$$ LANGUAGE plpgsql;

-- Exécuter avec: SELECT cleanup_old_notifications();
-- Ou via cron: 0 2 * * * psql -U postgres social_network -c "SELECT cleanup_old_notifications();"

---
--- 7️⃣ FONCTION DE STATISTIQUES - POSTS POPULAIRES
---

CREATE OR REPLACE FUNCTION get_trending_posts(days INTEGER DEFAULT 7)
RETURNS TABLE (
    post_id INTEGER,
    likes_count BIGINT,
    comments_count BIGINT,
    engagement_score DECIMAL,
    username VARCHAR
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        p.id,
        (SELECT COUNT(*) FROM likes WHERE likes.post_id = p.id)::BIGINT,
        (SELECT COUNT(*) FROM comments WHERE comments.post_id = p.id)::BIGINT,
        ((SELECT COUNT(*) FROM likes WHERE likes.post_id = p.id) + 
         (SELECT COUNT(*) FROM comments WHERE comments.post_id = p.id) * 2)::DECIMAL,
        u.username
    FROM posts p
    JOIN users u ON p.user_id = u.id
    WHERE p.created_at >= CURRENT_TIMESTAMP - (days || ' days')::INTERVAL
    ORDER BY engagement_score DESC
    LIMIT 50;
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT * FROM get_trending_posts(7);

---
--- 8️⃣ FONCTION - SUGGESTIONS D'AMIS
---

CREATE OR REPLACE FUNCTION get_friend_suggestions(user_id INTEGER, limit_count INTEGER DEFAULT 10)
RETURNS TABLE (
    suggested_user_id INTEGER,
    suggested_username VARCHAR,
    mutual_friends_count BIGINT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        u.id,
        u.username,
        COUNT(DISTINCT f2.user_id_1)::BIGINT as mutual
    FROM users u
    -- Amis de mes amis
    LEFT JOIN friendships f1 ON f1.user_id_1 = user_id AND f1.status = 'accepted'
    LEFT JOIN friendships f2 ON 
        ((f2.user_id_1 = f1.user_id_2 OR f2.user_id_2 = f1.user_id_2) 
        AND f2.status = 'accepted')
    WHERE u.id != user_id
      AND u.id NOT IN (
        SELECT user_id_2 FROM friendships WHERE user_id_1 = user_id
        UNION
        SELECT user_id_1 FROM friendships WHERE user_id_2 = user_id
      )
    GROUP BY u.id, u.username
    ORDER BY mutual DESC
    LIMIT limit_count;
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT * FROM get_friend_suggestions(1, 10);

---
--- 9️⃣ FONCTION - RAPPORT D'ACTIVITÉ UTILISATEUR
---

CREATE OR REPLACE FUNCTION get_user_activity_report(user_id INTEGER)
RETURNS TABLE (
    posts_count BIGINT,
    comments_count BIGINT,
    likes_given BIGINT,
    likes_received BIGINT,
    followers_count BIGINT,
    following_count BIGINT,
    total_engagement BIGINT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        (SELECT COUNT(*) FROM posts WHERE posts.user_id = user_id)::BIGINT,
        (SELECT COUNT(*) FROM comments WHERE comments.user_id = user_id)::BIGINT,
        (SELECT COUNT(*) FROM likes WHERE likes.user_id = user_id)::BIGINT,
        (SELECT COUNT(*) FROM likes 
         WHERE likes.post_id IN (SELECT id FROM posts WHERE posts.user_id = user_id))::BIGINT,
        (SELECT COUNT(*) FROM friendships 
         WHERE (user_id_1 = user_id OR user_id_2 = user_id) AND status = 'accepted')::BIGINT,
        (SELECT COUNT(*) FROM friendships 
         WHERE (user_id_1 = user_id OR user_id_2 = user_id) AND status = 'accepted')::BIGINT,
        ((SELECT COUNT(*) FROM posts WHERE posts.user_id = user_id)
        + (SELECT COUNT(*) FROM comments WHERE comments.user_id = user_id)
        + (SELECT COUNT(*) FROM likes WHERE likes.user_id = user_id))::BIGINT;
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT * FROM get_user_activity_report(1);

---
--- 🔟 FONCTION - RECHERCHE AVANCÉE
---

CREATE OR REPLACE FUNCTION search_posts(search_query TEXT, limit_count INTEGER DEFAULT 20)
RETURNS TABLE (
    post_id INTEGER,
    username VARCHAR,
    content TEXT,
    created_at TIMESTAMP WITH TIME ZONE,
    likes_count BIGINT,
    relevance_score DECIMAL
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        p.id,
        u.username,
        p.content,
        p.created_at,
        (SELECT COUNT(*) FROM likes WHERE likes.post_id = p.id)::BIGINT,
        (
            CASE 
                WHEN p.content ILIKE '%' || search_query || '%' THEN 1.0
                WHEN p.content ILIKE search_query || '%' THEN 0.8
                ELSE 0.5
            END
        )::DECIMAL
    FROM posts p
    JOIN users u ON p.user_id = u.id
    WHERE p.content ILIKE '%' || search_query || '%'
       OR u.username ILIKE '%' || search_query || '%'
    ORDER BY relevance_score DESC, p.created_at DESC
    LIMIT limit_count;
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT * FROM search_posts('python', 20);

---
--- 1️⃣1️⃣ FONCTION - BLOCAGE D'UTILISATEUR
---

CREATE OR REPLACE FUNCTION block_user(blocker_id INTEGER, blocked_id INTEGER)
RETURNS void AS $$
DECLARE
    user_id_1 INTEGER;
    user_id_2 INTEGER;
BEGIN
    -- Assurer que user_id_1 < user_id_2
    user_id_1 := LEAST(blocker_id, blocked_id);
    user_id_2 := GREATEST(blocker_id, blocked_id);
    
    -- Vérifier si amitié existe
    IF EXISTS (SELECT 1 FROM friendships WHERE friendships.user_id_1 = user_id_1 AND friendships.user_id_2 = user_id_2) THEN
        UPDATE friendships 
        SET status = 'blocked' 
        WHERE friendships.user_id_1 = user_id_1 AND friendships.user_id_2 = user_id_2;
    ELSE
        INSERT INTO friendships (user_id_1, user_id_2, status, action_user_id)
        VALUES (user_id_1, user_id_2, 'blocked', blocker_id);
    END IF;
    
    -- Supprimer les messages entre les deux utilisateurs
    DELETE FROM messages 
    WHERE (sender_id = blocker_id AND receiver_id = blocked_id)
       OR (sender_id = blocked_id AND receiver_id = blocker_id);
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT block_user(1, 2);

---
--- 1️⃣2️⃣ FONCTION - DÉBLOQUER UN UTILISATEUR
---

CREATE OR REPLACE FUNCTION unblock_user(blocker_id INTEGER, blocked_id INTEGER)
RETURNS void AS $$
DECLARE
    user_id_1 INTEGER;
    user_id_2 INTEGER;
BEGIN
    user_id_1 := LEAST(blocker_id, blocked_id);
    user_id_2 := GREATEST(blocker_id, blocked_id);
    
    DELETE FROM friendships 
    WHERE friendships.user_id_1 = user_id_1 
      AND friendships.user_id_2 = user_id_2 
      AND status = 'blocked';
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT unblock_user(1, 2);

---
--- 1️⃣3️⃣ FONCTION - VÉRIFIER SI BLOQUÉ
---

CREATE OR REPLACE FUNCTION is_user_blocked(user_a INTEGER, user_b INTEGER)
RETURNS BOOLEAN AS $$
DECLARE
    user_id_1 INTEGER;
    user_id_2 INTEGER;
BEGIN
    user_id_1 := LEAST(user_a, user_b);
    user_id_2 := GREATEST(user_a, user_b);
    
    RETURN EXISTS (
        SELECT 1 FROM friendships 
        WHERE friendships.user_id_1 = user_id_1 
          AND friendships.user_id_2 = user_id_2 
          AND status = 'blocked'
    );
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT is_user_blocked(1, 2);

---
--- 1️⃣4️⃣ FONCTION - FEED PERSONNALISÉ
---

CREATE OR REPLACE FUNCTION get_personalized_feed(user_id INTEGER, limit_count INTEGER DEFAULT 20)
RETURNS TABLE (
    post_id INTEGER,
    username VARCHAR,
    content TEXT,
    image_url VARCHAR,
    created_at TIMESTAMP WITH TIME ZONE,
    likes_count BIGINT,
    comments_count BIGINT,
    is_liked BOOLEAN
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        p.id,
        u.username,
        p.content,
        p.image_url,
        p.created_at,
        (SELECT COUNT(*) FROM likes WHERE likes.post_id = p.id)::BIGINT,
        (SELECT COUNT(*) FROM comments WHERE comments.post_id = p.id)::BIGINT,
        EXISTS(SELECT 1 FROM likes WHERE likes.post_id = p.id AND likes.user_id = user_id)
    FROM posts p
    JOIN users u ON p.user_id = u.id
    -- Posts d'amis acceptés ou propres posts
    WHERE p.user_id = user_id 
       OR EXISTS (
           SELECT 1 FROM friendships 
           WHERE ((friendships.user_id_1 = user_id AND friendships.user_id_2 = p.user_id)
              OR (friendships.user_id_2 = user_id AND friendships.user_id_1 = p.user_id))
           AND friendships.status = 'accepted'
       )
    -- Exclure les posts d'utilisateurs bloqués
    AND NOT is_user_blocked(user_id, p.user_id)
    ORDER BY p.created_at DESC
    LIMIT limit_count;
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT * FROM get_personalized_feed(1, 20);

---
--- 1️⃣5️⃣ FONCTION - STATISTIQUES GLOBALES
---

CREATE OR REPLACE FUNCTION get_platform_stats()
RETURNS TABLE (
    total_users BIGINT,
    total_posts BIGINT,
    total_comments BIGINT,
    total_likes BIGINT,
    active_users_today BIGINT,
    active_users_week BIGINT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        (SELECT COUNT(*) FROM users)::BIGINT,
        (SELECT COUNT(*) FROM posts)::BIGINT,
        (SELECT COUNT(*) FROM comments)::BIGINT,
        (SELECT COUNT(*) FROM likes)::BIGINT,
        (SELECT COUNT(DISTINCT user_id) FROM posts WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '1 day')::BIGINT,
        (SELECT COUNT(DISTINCT user_id) FROM posts WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '7 days')::BIGINT;
END;
$$ LANGUAGE plpgsql;

-- Utilisation: SELECT * FROM get_platform_stats();

---
--- 1️⃣6️⃣ CONTRAINTE - EMPÊCHER L'AUTO-AMITIÉ
---

ALTER TABLE friendships 
ADD CONSTRAINT check_not_friend_self 
CHECK (user_id_1 != user_id_2);

---
--- 1️⃣7️⃣ VUE - AMIS ACCEPTÉS
---

CREATE OR REPLACE VIEW accepted_friendships AS
SELECT 
    CASE 
        WHEN user_id_1 < user_id_2 THEN user_id_1 
        ELSE user_id_2 
    END as user_1,
    CASE 
        WHEN user_id_1 < user_id_2 THEN user_id_2 
        ELSE user_id_1 
    END as user_2
FROM friendships
WHERE status = 'accepted';

---
--- 1️⃣8️⃣ VUE - FEED SOCIAL
---

CREATE OR REPLACE VIEW social_feed AS
SELECT 
    p.id as post_id,
    u.id as user_id,
    u.username,
    u.profile_image_url,
    p.content,
    p.image_url,
    p.location,
    p.created_at,
    (SELECT COUNT(*) FROM likes WHERE likes.post_id = p.id) as likes_count,
    (SELECT COUNT(*) FROM comments WHERE comments.post_id = p.id) as comments_count
FROM posts p
JOIN users u ON p.user_id = u.id
WHERE p.created_at >= CURRENT_TIMESTAMP - INTERVAL '7 days'
ORDER BY p.created_at DESC;
