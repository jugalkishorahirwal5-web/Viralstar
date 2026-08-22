# Viralstar
Viralstar is bast app in social media app 
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>ViralStar</title>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,sans-serif;
  background:#f4f4f4;
  color:#222;
}
header{
  position:sticky;
  top:0;
  z-index:100;
  height:60px;
  background:#fff;
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:0 15px;
  box-shadow:0 2px 10px #ccc;
}
.logo{
  font-size:27px;
  font-weight:bold;
  background:linear-gradient(45deg,#833ab4,#fd1d1d,#fcb045);
  -webkit-background-clip:text;
  color:transparent;
}
.container{
  width:100%;
  max-width:650px;
  margin:auto;
  padding:15px 10px 90px;
}
.card{
  background:#fff;
  padding:15px;
  border-radius:15px;
  margin-bottom:15px;
  box-shadow:0 2px 8px #ddd;
}
input,textarea,button{
  width:100%;
  padding:12px;
  margin:6px 0;
  border:1px solid #ddd;
  border-radius:9px;
}
button{
  border:0;
  background:#833ab4;
  color:#fff;
  font-weight:bold;
}
.nav{
  position:fixed;
  bottom:0;
  left:0;
  right:0;
  height:65px;
  background:#fff;
  display:flex;
  justify-content:space-around;
  align-items:center;
  box-shadow:0 -2px 10px #ccc;
  z-index:200;
}
.nav button{
  width:auto;
  background:none;
  color:#222;
}
.page{display:none}
.active{display:block}
.avatar{
  width:55px;
  height:55px;
  border-radius:50%;
  display:flex;
  justify-content:center;
  align-items:center;
  background:linear-gradient(45deg,#833ab4,#fd1d1d,#fcb045);
  color:#fff;
  font-size:22px;
  font-weight:bold;
}
.user{
  display:flex;
  align-items:center;
  gap:10px;
}
.media{
  width:100%;
  max-height:600px;
  object-fit:cover;
  border-radius:12px;
  margin-top:10px;
}
.actions{
  display:flex;
  gap:7px;
}
.actions button{
  background:#eee;
  color:#222;
}
.reel{
  width:100%;
  height:75vh;
  background:#000;
  border-radius:15px;
  object-fit:contain;
}
.chatBox{
  height:350px;
  overflow-y:auto;
  background:#eee;
  padding:10px;
  border-radius:10px;
}
.msg{
  background:#fff;
  padding:9px;
  border-radius:10px;
  margin:5px 0;
}
.msg.me{
  background:#833ab4;
  color:#fff;
  text-align:right;
}
</style>
</head>

<body>

<!-- AUTH -->

<div id="authPage" class="container">

<div id="loginBox" class="card">

<h1 class="logo">ViralStar</h1>
<h3>Login</h3>

<input id="loginEmail" type="email" placeholder="Email">
<input id="loginPassword" type="password" placeholder="Password">

<button onclick="loginUser()">Login</button>

<p>
Account नहीं है?
<a href="#" onclick="showSignup()">Signup</a>
</p>

<p id="loginMsg"></p>

</div>


<div id="signupBox" class="card" style="display:none">

<h1 class="logo">ViralStar</h1>
<h3>Create Account</h3>

<input id="signupName" placeholder="नाम">
<input id="signupEmail" type="email" placeholder="Email">
<input id="signupPassword" type="password" placeholder="Password">

<button onclick="signupUser()">Signup</button>

<p>
पहले से Account है?
<a href="#" onclick="showLogin()">Login</a>
</p>

<p id="signupMsg"></p>

</div>

</div>


<!-- MAIN APP -->

<div id="mainApp" style="display:none">

<header>

<div class="logo">ViralStar</div>

<button onclick="logoutUser()" style="width:auto">
Logout
</button>

</header>


<!-- HOME -->

<section id="homePage" class="page active">

<div class="container">

<div class="card">

<h3>➕ Create Post</h3>

<textarea id="caption"
placeholder="आप क्या सोच रहे हैं?"></textarea>

<input id="postFile"
type="file"
accept="image/*,video/*">

<button onclick="createPost()">
Post Upload करें
</button>

<p id="postMsg"></p>

</div>

<h3>🏠 Home Feed</h3>

<div id="feed"></div>

</div>

</section>


<!-- REELS -->

<section id="reelsPage" class="page">

<div class="container">

<div class="card">

<h3>🎬 Upload Reel</h3>

<input id="reelFile"
type="file"
accept="video/*">

<input id="reelCaption"
placeholder="Reel caption">

<button onclick="uploadReel()">
Reel Upload
</button>

<p id="reelMsg"></p>

</div>

<div id="reels"></div>

</div>

</section>


<!-- PROFILE -->

<section id="profilePage" class="page">

<div class="container">

<div class="card" style="text-align:center">

<div id="profileAvatar"
class="avatar"
style="margin:auto">
V
</div>

<h2 id="profileName">User</h2>

<p id="profileEmail"></p>

<div id="followStats"></div>

<button onclick="editProfile()">
✏️ Edit Profile
</button>

</div>

<h3>📸 My Posts</h3>

<div id="myPosts"></div>

</div>

</section>


<!-- CHAT -->

<section id="chatPage" class="page">

<div class="container">

<div class="card">

<h3>💬 ViralStar Chat</h3>

<input id="chatUser"
placeholder="जिस User को message भेजना है उसका UID">

<button onclick="openChat()">
Chat Open करें
</button>

</div>

<div class="card">

<div id="chatBox" class="chatBox"></div>

<input id="chatMessage"
placeholder="Message लिखें">

<button onclick="sendMessage()">
Send
</button>

</div>

</div>

</section>


<!-- NOTIFICATIONS -->

<section id="notificationPage" class="page">

<div class="container">

<div class="card">

<h2>🔔 Notifications</h2>

<div id="notifications">
कोई notification नहीं।
</div>

</div>

</div>

</section>


<!-- ADMIN -->

<section id="adminPage" class="page">

<div class="container">

<div class="card">

<h2>🛡️ Admin Panel</h2>

<p id="adminStatus"></p>

<button onclick="loadAllUsers()">
Users देखें
</button>

<button onclick="loadAllPosts()">
Posts देखें
</button>

</div>

<div id="adminContent"></div>

</div>

</section>


<!-- NAVIGATION -->

<div class="nav">

<button onclick="showPage('homePage')">
🏠<br>Home
</button>

<button onclick="showPage('reelsPage')">
🎬<br>Reels
</button>

<button onclick="showPage('chatPage')">
💬<br>Chat
</button>

<button onclick="showPage('notificationPage')">
🔔<br>Alerts
</button>

<button onclick="showPage('profilePage')">
👤<br>Profile
</button>

<button onclick="showPage('adminPage')">
🛡️<br>Admin
</button>

</div>

</div>


<script type="module">

import {
initializeApp
}
from
"https://www.gstatic.com/firebasejs/12.1.0/firebase-app.js";


import {
getAuth,
createUserWithEmailAndPassword,
signInWithEmailAndPassword,
onAuthStateChanged,
signOut
}
from
"https://www.gstatic.com/firebasejs/12.1.0/firebase-auth.js";


import {
getDatabase,
ref,
set,
get,
push,
onValue,
remove
}
from
"https://www.gstatic.com/firebasejs/12.1.0/firebase-database.js";


import {
getStorage,
ref as storageRef,
uploadBytes,
getDownloadURL
}
from
"https://www.gstatic.com/firebasejs/12.1.0/firebase-storage.js";


/* FIREBASE CONFIG */

const firebaseConfig={

apiKey:
"AIzaSyDgGIfSzazlwkbZ1SfKpuUh1T6SvNBS1VY",

authDomain:
"viralstar-e41d0.firebaseapp.com",

databaseURL:
"https://viralstar-e41d0-default-rtdb.firebaseio.com",

projectId:
"viralstar-e41d0",

storageBucket:
"viralstar-e41d0.firebasestorage.app",

messagingSenderId:
"677257487648",

appId:
"1:677257487648:web:ab90b341ff6854fa8a2345",

measurementId:
"G-3JJNTBRN40"

};


const app=initializeApp(firebaseConfig);

const auth=getAuth(app);

const db=getDatabase(app);

const storage=getStorage(app);

let currentUser=null;

let selectedChatUser=null;


/* AUTH */

window.signupUser=async()=>{

const name=signupName.value.trim();

const email=signupEmail.value.trim();

const password=signupPassword.value;

if(!name||!email||!password){

signupMsg.innerText="सभी जानकारी भरें";

return;

}

try{

const result=
await createUserWithEmailAndPassword(
auth,email,password
);

const user=result.user;

await set(
ref(db,"users/"+user.uid),
{
uid:user.uid,
name:name,
email:email,
createdAt:Date.now()
}
);

}catch(error){

signupMsg.innerText=error.message;

}

};


window.loginUser=async()=>{

try{

await signInWithEmailAndPassword(
auth,
loginEmail.value,
loginPassword.value
);

}catch(error){

loginMsg.innerText=error.message;

}

};


window.logoutUser=async()=>{

await signOut(auth);

};


window.showSignup=()=>{

loginBox.style.display="none";

signupBox.style.display="block";

};


window.showLogin=()=>{

signupBox.style.display="none";

loginBox.style.display="block";

};


/* AUTH STATE */

onAuthStateChanged(auth,user=>{

if(user){

currentUser=user;

authPage.style.display="none";

mainApp.style.display="block";

loadFeed();

loadReels();

loadProfile();

loadNotifications();

}else{

authPage.style.display="block";

mainApp.style.display="none";

}

});


/* PAGE */

window.showPage=(page)=>{

document
.querySelectorAll(".page")
.forEach(x=>x.classList.remove("active"));

document
.getElementById(page)
.classList.add("active");

};


/* CREATE POST */

window.createPost=async()=>{

const file=postFile.files[0];

const text=caption.value.trim();

if(!file){

alert("Photo या Video चुनें");

return;

}

postMsg.innerText="Uploading...";

try{

const filename=
Date.now()+"_"+file.name;

const fileRef=
storageRef(
storage,
"posts/"+currentUser.uid+"/"+filename
);

await uploadBytes(fileRef,file);

const url=
await getDownloadURL(fileRef);

const postRef=
push(ref(db,"posts"));

await set(postRef,{

postId:postRef.key,

uid:currentUser.uid,

caption:text,

mediaUrl:url,

mediaType:
file.type.startsWith("video")
?"video":"image",

createdAt:Date.now()

});

postMsg.innerText="✅ Post uploaded";

caption.value="";

postFile.value="";

}catch(error){

postMsg.innerText=error.message;

}

};


/* FEED */

function loadFeed(){

onValue(
ref(db,"posts"),
snapshot=>{

feed.innerHTML="";

const posts=[];

snapshot.forEach(child=>{

posts.push(child.val());

});

posts.sort(
(a,b)=>b.createdAt-a.createdAt
);

posts.forEach(post=>{

renderPost(post,feed);

});

});

}


/* POST */

async function renderPost(post,parent){

const userSnap=
await get(
ref(db,"users/"+post.uid)
);

const user=
userSnap.exists()
?userSnap.val()
:{name:"User"};

const card=
document.createElement("div");

card.className="card";

let media="";

if(post.mediaType==="video"){

media=
`<video class="media"
controls
src="${post.mediaUrl}">
</video>`;

}else{

media=
`<img class="media"
src="${post.mediaUrl}">`;

}

card.innerHTML=`

<div class="user">

<div class="avatar">
${user.name.charAt(0).toUpperCase()}
</div>

<div>
<b>${escapeHTML(user.name)}</b>
<br>
<small>${new Date(post.createdAt)
.toLocaleString()}</small>
</div>

</div>

${media}

<p>${escapeHTML(post.caption||"")}</p>

<div class="actions">

<button onclick="toggleLike('${post.postId}')">
❤️ Like
</button>

<button onclick="addComment('${post.postId}')">
💬 Comment
</button>

<button onclick="toggleFollow('${post.uid}')">
👥 Follow
</button>

</div>

<div id="like-${post.postId}">
0 Likes
</div>

<div id="comments-${post.postId}"></div>

`;

parent.appendChild(card);

loadLikes(post.postId);

loadComments(post.postId);

}


/* LIKE */

window.toggleLike=async(postId)=>{

if(!currentUser)return;

const likeRef=
ref(
db,
"likes/"+postId+"/"+currentUser.uid
);

const snap=await get(likeRef);

if(snap.exists()){

await remove(likeRef);

}else{

await set(
likeRef,
{
uid:currentUser.uid,
createdAt:Date.now()
}
);

}

};


function loadLikes(postId){

onValue(
ref(db,"likes/"+postId),
snapshot=>{

const count=
snapshot.exists()
?Object.keys(snapshot.val()).length
:0;

const box=
document.getElementById(
"like-"+postId
);

if(box)
box.innerText=
"❤️ "+count+" Likes";

});

}


/* COMMENTS */

window.addComment=async(postId)=>{

const text=
prompt("Comment लिखें:");

if(!text)return;

const commentRef=
push(re
