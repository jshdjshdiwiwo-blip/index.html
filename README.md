<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love Habiba</title>

<style>
body{
    margin:0;
    padding:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff758c,#ff7eb3);
    font-family:'Segoe UI',sans-serif;
    overflow:hidden;
}

.card{
    background:white;
    width:90%;
    max-width:380px;
    padding:30px;
    border-radius:25px;
    text-align:center;
    box-shadow:0 20px 40px rgba(0,0,0,0.2);
    animation:fadeIn 2s ease;
}

.card img{
    width:160px;
    height:160px;
    object-fit:cover;
    border-radius:50%;
    border:6px solid #ff4d6d;
    margin-bottom:15px;
}

h1{
    color:#ff4d6d;
    margin:10px 0;
}

p{
    color:#555;
    font-size:1.1rem;
}

button{
    margin-top:20px;
    padding:12px 30px;
    border:none;
    border-radius:50px;
    background:#ff4d6d;
    color:white;
    font-size:1.1rem;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    transform:scale(1.1);
}

#proposal{
    display:none;
    margin-top:20px;
    animation:fadeIn 1.5s ease;
}

.heart{
    font-size:50px;
    animation:beat 1s infinite alternate;
}

@keyframes beat{
    to{transform:scale(1.3);}
}

@keyframes fadeIn{
    from{opacity:0; transform:translateY(30px);}
    to{opacity:1; transform:translateY(0);}
}

/* floating hearts */
.heart-float{
    position:absolute;
    bottom:-20px;
    font-size:24px;
    animation:float 6s linear infinite;
}

@keyframes float{
    to{
        transform:translateY(-110vh);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="card">
    <!-- এখানে ছবি বসাও -->
    <img src="habiba.jpg" alt="Habiba">

    <h1>Habiba ❤️</h1>
    <p>Every moment with you feels like magic…</p>

    <button onclick="showLove()">Click Here</button>

    <div id="proposal">
        <div class="heart">❤️</div>
        <h2>Will you be mine forever?</h2>
        <p>You are my smile, my peace, my everything.</p>
    </div>
</div>

<script>
function showLove(){
    document.getElementById("proposal").style.display="block";
    document.querySelector("button").style.display="none";

    for(let i=0;i<25;i++){
        let h=document.createElement("div");
        h.className="heart-float";
        h.innerHTML="❤️";
        h.style.left=Math.random()*100+"vw";
        h.style.animationDuration=(Math.random()*3+4)+"s";
        document.body.appendChild(h);
    }
}
</script>

</body>
</html>
