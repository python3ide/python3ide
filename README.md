<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="https://pyscript.net/releases/2024.6.1/pyscript.css"/>
<script defer src="https://pyscript.net/releases/2024.6.1/pyscript.js"></script>
</head>
<body>
<py-script>
import webbrowser

def play(url):
    if url:
        webbrowser.open('shturl.cc/54n26yB2yGjoqsa' + url)
</py-script>

<input type="text" id="video_url" placeholder="粘贴视频地址">
<button onclick="run()">播放VIP视频</button>
<script>
function run(){
    let val = document.getElementById("video_url").value;
    pyscript.run(`play("${val}")`);
}
</script>
</body>
</html>
