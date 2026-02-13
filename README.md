# valentine14
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Will You Be My Valentine?</title>

<style>
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    font-family: Arial, sans-serif;
    overflow: hidden;
}

.container {
    text-align: center;
    background: white;
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    position: relative;
}

h1 {
    color: #ff4b6e;
}

button {
    padding: 12px 25px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    margin: 15px;
    transition: 0.3s;
}

#yesBtn {
    background-color: #ff4b6e;
    color: white;
}

#yesBtn:hover {
    transform: scale(1.1);
}

#noBtn {
    background-color: #444;
    color: white;
    position: absolute;
}

#result {
    margin-top: 20px;
    font-size: 24px;
    color: #ff4b6e;
    font-weight: bold;
}
</style>
</head>

<body>

<div class="container">
    <h1>hello Mahi Will You Be My Valentine? 💖</h1>
    <button id="yesBtn">Yes 💕</button>
    <button id="noBtn">No 😢</button>
    <div id="result"></div>
</div>

<script>
const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const result = document.getElementById("result");

// Yes Button Click
yesBtn.addEventListener("click", () => {
    result.innerHTML = "Hurreyyy!!🎉💘";
});

// No Button Repel Effect
noBtn.addEventListener("mouseover", () => {
    const container = document.querySelector(".container");
    const containerRect = container.getBoundingClientRect();

    const randomX = Math.random() * (containerRect.width - 100);
    const randomY = Math.random() * (containerRect.height - 50);

    noBtn.style.left = randomX + "px";
    noBtn.style.top = randomY + "px";
});
</script>

</body>
</html>
