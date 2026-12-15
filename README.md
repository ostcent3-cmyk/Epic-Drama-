
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Drama Epic | Movies & Entertainment</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#08090d;color:#fff;font-family:Arial,sans-serif}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
header{height:75px;background:#101116;display:flex;align-items:center;justify-content:space-between;padding:0 5%;border-bottom:1px solid #252630;position:sticky;top:0;z-index:5}
.logo{font-size:25px;font-weight:900;color:#fff}
.logo span{color:#e7a52c}
nav{display:flex;gap:12px;align-items:center}
nav button,.secondary{background:transparent;color:#ddd;border:0;padding:10px}
nav button:hover,.active{color:#e7a52c}
button.primary{background:#e7a52c;color:#111;border:0;border-radius:7px;padding:12px 20px;font-weight:bold}
button.danger{background:#a52a2a;color:#fff;border:0;border-radius:6px;padding:8px 12px}
.container{max-width:1250px;margin:auto;padding:30px 5%}
.hero{min-height:330px;padding:65px 35px;background:linear-gradient(90deg,#11131a,#24202a,#11131a);border-radius:15px;margin-bottom:35px;display:flex;flex-direction:column;justify-content:center}
.hero small{color:#e7a52c;letter-spacing:3px}
.hero h1{font-size:clamp(38px,7vw,65px);margin:15px 0}
.hero p{color:#bbb;max-width:500px;line-height:1.6}
.section-title{margin:25px 0;font-size:24px}
.movies{display:grid;grid-template-columns:repeat(auto-fill,minmax(165px,1fr));gap:20px}
.movie{background:#15161d;border-radius:10px;overflow:hidden}
.movie img{width:100%;height:230px;object-fit:cover;background:#242630}
.movie-info{padding:13px}
.movie-info h3{font-size:16px;margin-bottom:7px}
.movie-info p{font-size:12px;color:#aaa;margin-bottom:10px}
.movie-info button{width:100%}
.panel{background:#15161d;padding:25px;border:1px solid #292a33;border-radius:12px;margin:20px 0}
.auth{max-width:420px;margin:70px auto}
input,textarea,select{width:100%;padding:13px;margin:8px 0 16px;background:#0d0e13;color:white;border:1px solid #383944;border-radius:6px}
label{font-size:13px;color:#ccc}
textarea{min-height:90px}
.auth button{width:100%}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:15px}
.stat{background:#20212a;padding:22px;border-radius:10px}
.stat p{color:#aaa;font-size:13px}
.stat h2{font-size:30px;color:#e7a52c;margin-top:10px}
.hidden{display:none!important}
.notice{padding:12px;background:#252630;color:#eee;border-radius:6px;margin:15px 0;line-height:1.5}
.video-box{margin:20px 0}
video{width:100%;max-height:70vh;background:#000;border-radius:10px}
table{width:100%;border-collapse:collapse;margin-top:20px}
td,th{text-align:left;padding:12px;border-bottom:1px solid #34343d;font-size:13px}
footer{text-align:center;color:#777;padding:35px}
@media(max-width:600px){
header{padding:0 12px;height:auto;min-height:70px;flex-wrap:wrap}
nav{order:3;width:100%;justify-content:center}
.account{font-size:11px}
.hero{padding:35px 20px}
.movies{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.movie img{height:190px}
}
</style>
</head>

<body>

<header>
<div class="logo">DRAMA <span>EPIC</span></div>
<nav>
<button onclick="showPage('home')">Home</button>
<button id="dashboardNav" class="hidden" onclick="showPage('dashboard')">Dashboard</button>
<button id="uploadNav" class="hidden" onclick="showPage('upload')">Upload Movie</button>
</nav>
<div class="account">
<span id="accountEmail">Guest</span>
<button id="logoutBtn" class="secondary hidden" onclick="logout()">Logout</button>
</div>
</header>

<main class="container">

<!-- LOGIN -->
<section id="loginPage" class="auth panel">
<h1>Welcome to <span style="color:#e7a52c">Drama Epic</span></h1>
<p style="color:#aaa;margin:12px 0 25px">Sign in or create your account to enjoy movies.</p>

<form id="authForm">
<label>Email address</label>
<input id="email" type="email" required placeholder="Enter your email">

<label>Password</label>
<input id="password" type="password" minlength="8" required placeholder="At least 8 characters">

<button class="primary" id="authButton">Sign In</button>
</form>

<button class="secondary" style="margin-top:15px" onclick="toggleAuth()">Create an account</button>
<p id="authMessage" class="notice hidden"></p>
</section>

<!-- HOME -->
<section id="homePage" class="hidden">

<div class="hero">
<small>WELCOME TO DRAMA EPIC</small>
<h1>Stories that<br>stay with you.</h1>
<p>Discover amazing movies, explore new worlds and enjoy entertainment in one destination.</p>
<br>
<button class="primary" style="width:max-content" onclick="document.getElementById('movieSection').scrollIntoView({behavior:'smooth'})">Explore Movies</button>
</div>

<h2 class="section-title" id="movieSection">Latest Movies</h2>
<input id="search" placeholder="Search movies..." oninput="renderMovies()">
<div id="movieGrid" class="movies"></div>

</section>

<!-- VIDEO PLAYER -->
<section id="playerPage" class="hidden">
<button class="secondary" onclick="showPage('home')">← Back to movies</button>
<div class="panel">
<h2 id="playerTitle"></h2>
<p id="playerDescription" style="color:#aaa;margin:12px 0"></p>
<div class="video-box">
<video id="moviePlayer" controls playsinline></video>
</div>
</div>
</section>

<!-- ADMIN DASHBOARD -->
<section id="dashboardPage" class="hidden">
<h1>Admin Dashboard</h1>
<p style="color:#aaa;margin:10px 0 25px">Drama Epic platform analytics</p>

<div class="stats">
<div class="stat"><p>Total Movies</p><h2 id="totalMovies">0</h2></div>
<div class="stat"><p>Total Uploads</p><h2 id="totalUploads">0</h2></div>
<div class="stat"><p>Total Views</p><h2 id="totalViews">0</h2></div>
<div class="stat"><p>Online Now</p><h2 id="onlineNow">0</h2></div>
</div>

<div class="panel">
<h2>Movie Analytics</h2>
<div style="overflow-x:auto">
<table>
<thead><tr><th>Movie</th><th>Views</th><th>Uploaded</th></tr></thead>
<tbody id="analyticsTable"></tbody>
</table>
</div>
</div>
<button class="primary" onclick="loadDashboard()">Refresh Analytics</button>
</section>

<!-- UPLOAD -->
<section id="uploadPage" class="hidden">
<h1>Upload a Movie</h1>
<p style="color:#aaa;margin:10px 0">Only the authorised administrator can upload movies.</p>

<div class="panel">
<form id="uploadForm">

<label>Movie Title</label>
<input id="movieTitle" required placeholder="Enter movie title">

<label>Description</label>
<textarea id="movieDescription" placeholder="Write a movie description"></textarea>

<label>Genre</label>
<select id="movieGenre">
<option>Drama</option>
<option>Action</option>
<option>Comedy</option>
<option>Horror</option>
<option>Romance</option>
<option>Thriller</option>
<option>Adventure</option>
<option>Science Fiction</option>
<option>Animation</option>
</select>

<label>Release Year</label>
<input id="movieYear" type="number" value="2026">

<label>Movie Video File</label>
<input id="videoFile" type="file" accept="video/*" required>

<label>Movie Poster (optional)</label>
<input id="posterFile" type="file" accept="image/png,image/jpeg,image/webp">

<button class="primary" id="uploadButton">Upload Movie</button>
<p id="uploadMessage" class="notice hidden"></p>
</form>
</div>
</section>

</main>

<footer>© 2026 Drama Epic. All Rights Reserved.</footer>

<script>
const SUPABASE_URL = "https://jutaphinlddqhviehncb.supabase.co";
const SUPABASE_KEY = "sb_publishable_zD96jkuwdXZnBSk_4NVWyA_St9lu1Fk";
const ADMIN_EMAIL = "centost3@gmail.com";

const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

let currentUser = null;
let movies = [];
let isSignup = false;
let heartbeatTimer = null;

const $ = id => document.getElementById(id);

function message(id,text){
  $(id).textContent = text;
  $(id).classList.remove("hidden");
}

function isAdmin(){
  return currentUser &&
    currentUser.email.toLowerCase() === ADMIN_EMAIL.toLowerCase();
}

function showPage(page){
  ["loginPage","homePage","playerPage","dashboardPage","uploadPage"]
  .forEach(id => $(id).classList.add("hidden"));

  const pages = {
    home:"homePage",
    login:"loginPage",
    player:"playerPage",
    dashboard:"dashboardPage",
    upload:"uploadPage"
  };

  if(page === "dashboard" || page === "upload"){
    if(!isAdmin()){
      alert("Administrator access only.");
      return;
    }
  }

  $(pages[page]).classList.remove("hidden");
  window.scrollTo(0,0);
}

function updateHeader(){
  $("accountEmail").textContent = currentUser ? currentUser.email : "Guest";
  $("logoutBtn").classList.toggle("hidden",!currentUser);
  $("dashboardNav").classList.toggle("hidden",!isAdmin());
  $("uploadNav").classList.toggle("hidden",!isAdmin());
}

function toggleAuth(){
  isSignup = !isSignup;
  $("authButton").textContent = isSignup ? "Create Account" : "Sign In";
  $("authMessage").classList.add("hidden");
}

$("authForm").addEventListener("submit",async e=>{
  e.preventDefault();

  const email = $("email").value.trim();
  const password = $("password").value;
  $("authButton").disabled = true;

  try{
    let result;

    if(isSignup){
      result = await db.auth.signUp({email,password});
    }else{
      result = await db.auth.signInWithPassword({email,password});
    }

    if(result.error) throw result.error;

    if(isSignup && !result.data.session){
      message("authMessage","Account created. Check your email to confirm your account, then sign in.");
    }else{
      currentUser = result.data.user || result.data.session?.user;
      await startApp();
    }
  }catch(err){
    message("authMessage",err.message);
  }finally{
    $("authButton").disabled = false;
  }
});

async function logout(){
  if(currentUser && heartbeatTimer){
    clearInterval(heartbeatTimer);
    heartbeatTimer = null;
  }
  await db.auth.signOut();
  currentUser = null;
  updateHeader();
  showPage("login");
}

async function startApp(){
  const {data} = await db.auth.getUser();
  currentUser = data.user;

  updateHeader();
  showPage("home");
  await loadMovies();
  startPresence();

  if(isAdmin()) await loadDashboard();
}

async function loadMovies(){
  const {data,error} = await db
    .from("movies")
    .select("id,title,description,genre,release_year,poster_path,video_path,created_at")
    .eq("published",true)
    .order("created_at",{ascending:false});

  if(error){
    console.error(error);
    return;
  }

  movies = data || [];
  renderMovies();
}

function renderMovies(){
  const query = $("search").value.toLowerCase();

  const filtered = movies.filter(movie =>
    (movie.title + " " + movie.genre + " " + movie.description)
    .toLowerCase().includes(query)
  );

  $("movieGrid").innerHTML = "";

  if(!filtered.length){
    $("movieGrid").innerHTML =
      "<p style='color:#aaa'>No movies found.</p>";
    return;
  }

  filtered.forEach(movie=>{
    let poster = "";

    if(movie.poster_path){
      poster = db.storage.from("movie-posters")
        .getPublicUrl(movie.poster_path).data.publicUrl;
    }

    const card = document.createElement("div");
    card.className = "movie";

    const image = document.createElement("img");
    image.src = poster || "";
    image.alt = movie.title;
    image.onerror = () => image.style.display = "none";

    const info = document.createElement("div");
    info.className = "movie-info";

    const title = document.createElement("h3");
    title.textContent = movie.title;

    const details = document.createElement("p");
    details.textContent = movie.genre + " • " + movie.release_year;

    const play = document.createElement("button");
    play.className = "primary";
    play.textContent = "▶ Watch Now";
    play.onclick = () => playMovie(movie);

    info.append(title,details,play);

    if(isAdmin()){
      const del = document.createElement("button");
      del.className = "danger";
      del.style.marginTop = "8px";
      del.textContent = "Delete";
      del.onclick = () => deleteMovie(movie);
      info.appendChild(del);
    }

    card.append(image,info);
    $("movieGrid").appendChild(card);
  });
}

async function playMovie(movie){
  showPage("player");
  $("playerTitle").textContent = movie.title;
  $("playerDescription").textContent = movie.description || "";
  $("moviePlayer").removeAttribute("src");

  const {data,error} = await db.storage
    .from("movie-files")
    .createSignedUrl(movie.video_path,3600);

  if(error){
    alert("Unable to play movie: " + error.message);
    return;
  }

  $("moviePlayer").src = data.signedUrl;
  $("moviePlayer").load();

  const key = "drama_epic_view_" + movie.id;

  if(!sessionStorage.getItem(key)){
    const result = await db.rpc("record_movie_view",{
      p_movie_id:movie.id
    });

    if(!result.error){
      sessionStorage.setItem(key,"1");
      if(isAdmin()) loadDashboard();
    }
  }
}

async function uploadMovie(e){
  e.preventDefault();

  if(!isAdmin()){
    alert("Administrator access only.");
    return;
  }

  const video = $("videoFile").files[0];
  const poster = $("posterFile").files[0];
  const title = $("movieTitle").value.trim();

  if(!video || !title){
    message("uploadMessage","Please enter a title and select a video.");
    return;
  }

  $("uploadButton").disabled = true;
  message("uploadMessage","Uploading movie... Please wait.");

  let videoPath = null;
  let posterPath = null;

  try{
    const cleanVideo = video.name.replace(/[^a-zA-Z0-9._-]/g,"-");
    videoPath = currentUser.id + "/" + crypto.randomUUID() + "-" + cleanVideo;

    const videoResult = await db.storage
      .from("movie-files")
      .upload(videoPath,video,{
        upsert:false,
        contentType:video.type || "video/mp4"
      });

    if(videoResult.error) throw videoResult.error;

    if(poster){
      const cleanPoster = poster.name.replace(/[^a-zA-Z0-9._-]/g,"-");
      posterPath = currentUser.id + "/" + crypto.randomUUID() + "-" + cleanPoster;

      const posterResult = await db.storage
        .from("movie-posters")
        .upload(posterPath,poster,{
          upsert:false,
          contentType:poster.type || "image/jpeg"
        });

      if(posterResult.error) throw posterResult.error;
    }

    const insertResult = await db.from("movies").insert({
      title:title,
      description:$("movieDescription").value.trim(),
      genre:$("movieGenre").value,
      release_year:Number($("movieYear").value) || new Date().getFullYear(),
      video_path:videoPath,
      poster_path:posterPath,
      uploaded_by:currentUser.id,
      published:true
    });

    if(insertResult.error) throw insertResult.error;

    $("uploadForm").reset();
    message("uploadMessage","Movie uploaded successfully!");

    await loadMovies();
    await loadDashboard();

  }catch(err){
    if(videoPath){
      await db.storage.from("movie-files").remove([videoPath]);
    }
    if(posterPath){
      await db.storage.from("movie-posters").remove([posterPath]);
    }
    message("uploadMessage","Upload failed: " + err.message);
  }finally{
    $("uploadButton").disabled = false;
  }
}

$("uploadForm").addEventListener("submit",uploadMovie);

async function deleteMovie(movie){
  if(!isAdmin()) return;

  if(!confirm("Delete " + movie.title + "?")) return;

  const {error} = await db.from("movies")
    .delete().eq("id",movie.id);

  if(error){
    alert(error.message);
    return;
  }

  if(movie.video_path){
    await db.storage.from("movie-files").remove([movie.video_path]);
  }

  if(movie.poster_path){
    await db.storage.from("movie-posters").remove([movie.poster_path]);
  }

  await loadMovies();
  await loadDashboard();
}

async function loadDashboard(){
  if(!isAdmin()) return;

  const [summary,analytics] = await Promise.all([
    db.rpc("admin_dashboard_stats"),
    db.rpc("admin_movie_analytics")
  ]);

  if(summary.error){
    console.error(summary.error);
    return;
  }

  const stats = summary.data?.[0] || {};

  $("totalMovies").textContent = Number(stats.total_movies || 0).toLocaleString();
  $("totalUploads").textContent = Number(stats.total_uploads || 0).toLocaleString();
  $("totalViews").textContent = Number(stats.total_views || 0).toLocaleString();
  $("onlineNow").textContent = Number(stats.online_now || 0).toLocaleString();

  $("analyticsTable").innerHTML = "";

  if(analytics.error){
    console.error(analytics.error);
    return;
  }

  (analytics.data || []).forEach(item=>{
    const row = document.createElement("tr");

    const name = document.createElement("td");
    name.textContent = item.title;

    const views = document.createElement("td");
    views.textContent = Number(item.views).toLocaleString();

    const date = document.createElement("td");
    date.textContent = new Date(item.uploaded_at).toLocaleDateString();

    row.append(name,views,date);
    $("analyticsTable").appendChild(row);
  });
}

let presenceId = null;

function startPresence(){
  if(!currentUser) return;

  if(heartbeatTimer) clearInterval(heartbeatTimer);

  if(!presenceId) presenceId = crypto.randomUUID();

  const heartbeat = async ()=>{
    await db.rpc("heartbeat_presence",{
      p_session_id:presenceId
    });

    if(isAdmin()) await loadDashboard();
  };

  heartbeat();
  heartbeatTimer = setInterval(heartbeat,30000);
}

window.addEventListener("beforeunload",()=>{
  if(currentUser && presenceId){
    db.rpc("leave_presence",{p_session_id:presenceId});
  }
});

db.auth.getSession().then(async ({data})=>{
  if(data.session){
    currentUser = data.session.user;
    await startApp();
  }else{
    showPage("login");
  }
});

db.auth.onAuthStateChange(async (_event,session)=>{
  currentUser = session?.user || null;
  updateHeader();

  if(currentUser){
    await loadMovies();
    showPage("home");
    startPresence();
  }else{
    showPage("login");
  }
});
</script>

</body>
</html>
