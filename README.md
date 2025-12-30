<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Моя соцсеть</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            background-color: #f0f2f5;
            color: #1c1e21;
        }
        .container {
            max-width: 600px;
            margin: 20px auto;
            padding: 20px;
        }
        h1 {
            text-align: center;
            margin-bottom: 20px;
            color: #1877f2;
        }
        .post-form {
            background-color: white;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }
        .post-form textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            resize: vertical;
            min-height: 80px;
            margin-bottom: 10px;
        }
        .file-input {
            margin: 10px 0;
        }
        button {
            background-color: #1877f2;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 14px;
        }
        button:hover {
            background-color: #166fe5;
        }
        .posts {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 1px 2px rgba(0,0,0,0.1);
        }
        .post {
            padding: 15px;
            border-bottom: 1px solid #eee;
            position: relative;
            transition: background-color 0.3s;
        }
        .post:last-child {
            border-bottom: none;
        }
        .post.new {
            background-color: #e3f2fd;
        }
        .post-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
            color: #65676b;
            font-size: 12px;
        }
        .post-content {
            margin-bottom: 10px;
            line-height: 1.5;
        }
        .post-image {
            max-width: 100%;
            height: auto;
            border-radius: 4px;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Моя соцсеть</h1>

        <!-- Форма для создания поста -->
        <div class="post-form">
            <textarea id="postText" placeholder="Напишите что-нибудь..."></textarea>
            <input type="file" id="postImage" class="file-input" accept="image/*">
            <button onclick="createPost()">Опубликовать</button>
        </div>

        <!-- Список постов -->
        <div class="posts" id="postsContainer"></div>
    </div>

    <script>
        let posts = [];
        let lastRenderedPostCount = 0;

        // Загрузка постов при открытии страницы
        document.addEventListener('DOMContentLoaded', function() {
            loadPosts();
            startAutoUpdate();
        });

        // Загружаем посты из localStorage
        function loadPosts() {
            const savedPosts = localStorage.getItem('socialNetworkPosts');
            if (savedPosts) {
                posts = JSON.parse(savedPosts);
            }
            renderPosts();
        }

        // Создаём новый пост
        function createPost() {
            const text = document.getElementById('postText').value.trim();
            const imageInput = document.getElementById('postImage');
            const imageFile = imageInput.files[0];

            if (!text && !imageFile) {
                alert('Напишите текст или выберите фото!');
                return;
            }

            const post = {
                id: Date.now(),
                text: text,
                imageUrl: '',
                createdAt: new Date().toLocaleString('ru-RU')
            };

            if (imageFile) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    post.imageUrl = e.target.result;
                    addPost(post);
                };
                reader.readAsDataURL(imageFile);
            } else {
                addPost(post);
            }

            document.getElementById('postText').value = '';
            document.getElementById('postImage').value = '';
        }

        // Добавляем пост и сохраняем
        function addPost(post) {
            posts.unshift(post);
            savePosts();
            renderPosts();
        }

        // Сохраняем в localStorage
        function savePosts() {
            localStorage.setItem('socialNetworkPosts', JSON.stringify(posts));
        }

        // Рендерим посты (только если изменилось количество)
        function renderPosts() {
            const container = document.getElementById('postsContainer');
            
            // Если количество постов не изменилось — не перерисовываем
            if (posts.length === lastRenderedPostCount) {
                return;
            }

            container.innerHTML = '';

            if (posts.length === 0) {
                container.innerHTML = '<p style="text-align: center; padding: 20px;">Пока нет постов.</p>';
                lastRenderedPostCount = 0;
                return;
            }

            posts.forEach((post, index) => {
                const postElement = document.createElement('div');
                postElement.className = 'post';
                
                // Выделяем новые посты (если они появились после последнего рендера)
                if (index < lastRenderedPostCount) {
                    postElement.classList.add('new');
                    setTimeout(() => postElement.classList.remove('new'), 1000);
                }

                const header = document.createElement('div');
                header.className = 'post-header';
                header.textContent = `Опубликовано: ${post.createdAt}`;

                const content = document.createElement('div');
                content.className = 'post-content';
                content.textContent = post.text;

                let imageElement = '';
                if (post.imageUrl) {
                    imageElement = `<img src="${post.imageUrl}" alt="Фото поста" class="post-image">`;
                }

                postElement.innerHTML = `
                    ${header.outerHTML}
                    ${content.outerHTML}
                    ${imageElement}
                `;

                container.appendChild(postElement);
            });

            lastRenderedPostCount = posts.length;
        }

        // Автоматическое обновление каждую секунду
        function startAutoUpdate() {
            setInterval(() => {
                loadPosts(); // Перезагружаем данные (на случай, если они изменились)
            }, 1000); // 1 секунда
        }
    </script>
</body>
</html>
