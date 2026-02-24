<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>

/* ===== RESET ===== */
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    scroll-behavior:smooth;
}

body{
    font-family: 'Segoe UI', sans-serif;
    background:#f5f7fa;
    color:#333;
}

/* ===== NAVBAR ===== */
header{
    background:#111;
    padding:15px 8%;
    position:fixed;
    width:100%;
    top:0;
    z-index:1000;
}

.navbar{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    color:#fff;
    font-size:22px;
    font-weight:bold;
}

.nav-links a{
    color:#fff;
    text-decoration:none;
    margin-left:25px;
    transition:0.3s;
}

.nav-links a:hover{
    color:#00bcd4;
}

/* ===== SECTIONS ===== */
section{
    padding:100px 8%;
    min-height:100vh;
}

/* ===== HOME ===== */
#home{
    display:flex;
    align-items:center;
    justify-content:space-between;
    flex-wrap:wrap;
}

.home-content{
    flex:1;
    min-width:280px;
}

.home-content h1{
    font-size:45px;
    margin-bottom:20px;
}

.home-content span{
    color:#00bcd4;
}

.home-content p{
    font-size:18px;
    margin-bottom:25px;
}

.btn{
    padding:10px 20px;
    background:#00bcd4;
    color:#fff;
    border:none;
    border-radius:5px;
    cursor:pointer;
    transition:0.3s;
}

.btn:hover{
    background:#0097a7;
}

.home-img{
    flex:1;
    text-align:center;
}

.home-img img{
    width:280px;
    height:280px;
    object-fit:cover;
    border-radius:50%;
    box-shadow:0 10px 30px rgba(0,0,0,0.2);
}

/* ===== ABOUT ===== */
#about{
    background:#fff;
}

#about h2{
    font-size:32px;
    margin-bottom:20px;
    color:#00bcd4;
}

#about p{
    max-width:800px;
    line-height:1.7;
}

/* ===== PROJECTS ===== */
#projects h2{
    font-size:32px;
    margin-bottom:30px;
    color:#00bcd4;
}

.project-container{
    display:flex;
    flex-wrap:wrap;
    gap:20px;
}

.project-card{
    flex:1 1 250px;
    background:#fff;
    padding:20px;
    border-radius:10px;
    box-shadow:0 5px 15px rgba(0,0,0,0.1);
    transition:0.3s;
}

.project-card:hover{
    transform:translateY(-8px);
}

.project-card h3{
    margin-bottom:10px;
}

/* ===== CONTACT ===== */
#contact{
    background:#fff;
}

#contact h2{
    font-size:32px;
    margin-bottom:20px;
    color:#00bcd4;
}

.contact-form{
    max-width:500px;
}

.contact-form input,
.contact-form textarea{
    width:100%;
    padding:10px;
    margin-bottom:15px;
    border:1px solid #ccc;
    border-radius:5px;
}

.contact-form button{
    width:100%;
}

/* ===== FOOTER ===== */
footer{
    background:#111;
    color:#fff;
    text-align:center;
    padding:20px;
}

/* ===== RESPONSIVE DESIGN ===== */
@media(max-width:768px){

    .navbar{
        flex-direction:column;
        gap:10px;
    }

    #home{
        flex-direction:column-reverse;
        text-align:center;
    }

    .home-content h1{
        font-size:32px;
    }

    section{
        padding:100px 5%;
    }

}

</style>
</head>

<body>

<!-- ===== NAVIGATION ===== -->
<header>
    <div class="navbar">
        <div class="logo">MyPortfolio</div>
        <div class="nav-links">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </div>
    </div>
</header>

<!-- ===== HOME ===== -->
<section id="home">
    <div class="home-content">
        <h1>Hello, I'm <br><span>Nandhini</span></h1>
        <p>
            I am a passionate Web Developer skilled in HTML, CSS, and JavaScript.
            I enjoy building responsive and user-friendly websites.
        </p>
        <button class="btn">Download CV</button>
    </div>

    <div class="home-img">
        <!-- Replace myphoto.jpg with your image file -->
        <img src="C:\Users\PURUSHOTH\Downloads\my pic.jpeg">
    </div>
</section>

<!-- ===== ABOUT ===== -->
<section id="about">
    <h2>About Me</h2>
    <p>
        I am a dedicated in web designing  with a strong foundation in front-end technologies.
        I love creating modern, clean, and responsive websites that provide great user experience.
        I am constantly learning and improving my skills.
    </p>
</section

<!-- ===== PROJECTS ===== -->
<section id="projects">
    <h2>My Projects</h2>

    <div class="project-container">
        <div class="project-card">
            <h3>Major Project</h3>
            <p>Autonomus self driving carusing machine learning</p>
        </div>

        <div class="project-card">
            <h3>Simple project</h3>
            <p>Python based face recognition,hand tracking,eye detection</p>
        </div>

        <div class="project-card">
            <h3>Mini project</h3>
            <p>password door lock system using IOT</p>
        </div>
    </div>
</section>

<!-- ===== CONTACT ===== -->
<section id="contact">
    <h2>Contact Me</h2>

    <div class="contact-form">
        <input type="text" placeholder="Your Name">
        <input type="email" placeholder="Your Email">
        <textarea rows="5" placeholder="Your Message"></textarea>
        <button class="btn">Send Message</button>
    </div>
</section>

<footer>
    © 2026 Your Name | All Rights Reserved
</footer>

</body>
</html>
