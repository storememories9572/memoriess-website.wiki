Welcome to the memoriess-website wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Memories</title>
    <link rel="manifest" href="manifest.json">
    <style>
        body { font-family: Arial, sans-serif; text-align: center; background-color: #f4f4f4; }
        .container { display: none; padding: 20px; }
        .login { margin-top: 50px; }
        .gallery img, .gallery video { width: 100%; max-width: 300px; margin: 10px; border-radius: 10px; transition: transform 0.3s ease-in-out; }
        .gallery img:hover, .gallery video:hover { transform: scale(1.05); }
        .gallery-item { display: inline-block; position: relative; }
        .delete-btn { position: absolute; top: 5px; right: 5px; background: red; color: white; border: none; cursor: pointer; padding: 5px; border-radius: 5px; }
        .recycle-bin { margin-top: 20px; border: 2px dashed gray; padding: 10px; }
        .folder { border: 2px solid #333; padding: 10px; margin: 10px; display: inline-block; cursor: pointer; background-color: #ddd; transition: background 0.3s; }
        .folder:hover { background-color: #bbb; }
        button { padding: 10px 20px; background: blue; color: white; border: none; cursor: pointer; transition: background 0.3s; }
        button:hover { background: darkblue; }
        input { margin: 10px; padding: 5px; }
        .logo { width: 150px; margin-top: 20px; }
    </style>
    <script>
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('service-worker.js');
        }
    </script>
</head>
<body>
    <div class="login">
        <h2>Enter Password to Access</h2>
        <input type="password" id="password" placeholder="Enter Password">
        <button onclick="checkPassword()">Submit</button>
        <p id="error" style="color: red;"></p>
    </div>
    
    <div class="container" id="content">
        <img src="logo.png" alt="Memories Logo" class="logo">
        <h1>Welcome to Memories</h1>
        <input type="file" id="fileInput" accept="image/*,video/*" multiple>
        <button onclick="uploadFiles()">Upload Files</button>
        <input type="text" id="folderName" placeholder="Folder Name">
        <button onclick="createFolder()">Create Folder</button>
        <div id="folders"></div>
        <div class="gallery" id="gallery"></div>
        <h2>Recycle Bin</h2>
        <div class="recycle-bin" id="recycleBin">No deleted items</div>
    </div>
    
    <script>
        let recycleBin = [];
        let folders = {};
        function checkPassword() {
            let password = document.getElementById("password").value;
            let validPasswords = ["harsh@8866964400", "sakshi@9175549417", "kartik@9359399368", "om@9370915110"];
            if (validPasswords.includes(password)) {
                sessionStorage.setItem("auth", "true");
                document.querySelector(".login").style.display = "none";
                document.getElementById("content").style.display = "block";
            } else {
                document.getElementById("error").innerText = "Incorrect password!";
            }
        }
        if (sessionStorage.getItem("auth") === "true") {
            document.querySelector(".login").style.display = "none";
            document.getElementById("content").style.display = "block";
        }
        
        function createFolder() {
            let folderName = document.getElementById("folderName").value;
            if (folderName && !folders[folderName]) {
                let foldersDiv = document.getElementById("folders");
                let folderDiv = document.createElement("div");
                folderDiv.className = "folder";
                folderDiv.innerText = folderName;
                folderDiv.onclick = function() { openFolder(folderName); };
                foldersDiv.appendChild(folderDiv);
                folders[folderName] = [];
            }
        }
        
        function uploadFiles() {
            let fileInput = document.getElementById("fileInput");
            let files = fileInput.files;
            let gallery = document.getElementById("gallery");
            
            for (let file of files) {
                let reader = new FileReader();
                reader.onload = function(e) {
                    let galleryItem = document.createElement("div");
                    galleryItem.className = "gallery-item";
                    
                    if (file.type.startsWith("image")) {
                        let img = document.createElement("img");
                        img.src = e.target.result;
                        galleryItem.appendChild(img);
                    } else if (file.type.startsWith("video")) {
                        let video = document.createElement("video");
                        video.src = e.target.result;
                        video.controls = true;
                        galleryItem.appendChild(video);
                    }
                    
                    let deleteBtn = document.createElement("button");
                    deleteBtn.innerText = "Delete";
                    deleteBtn.className = "delete-btn";
                    deleteBtn.onclick = function() { deleteItem(galleryItem, e.target.result, file.type); };
                    galleryItem.appendChild(deleteBtn);
                    gallery.appendChild(galleryItem);
                };
                reader.readAsDataURL(file);
            }
        }
    </script>
</body>
</html>
