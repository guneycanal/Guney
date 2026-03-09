# Guney
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Secret Chat</title>

<script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-auth.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-firestore.js"></script>

<style>
body{
font-family:Arial;
text-align:center;
margin-top:40px;
}
input{
padding:10px;
margin:5px;
}
button{
padding:10px 20px;
}
#chat{
margin-top:20px;
}
</style>
</head>

<body>

<h2>Secret Chat</h2>

<div id="login">

<input id="email" placeholder="email"><br>
<input id="password" type="password" placeholder="password"><br>

<button onclick="register()">Register</button>
<button onclick="login()">Login</button>

</div>

<div id="waiting" style="display:none;">
<p>Admin approval required</p>
</div>

<div id="chat" style="display:none;">

<input id="message" placeholder="message">
<button onclick="sendMessage()">Send</button>

<div id="messages"></div>

</div>

<script>

const firebaseConfig = {
apiKey: "APIKEY",
authDomain: "APP.firebaseapp.com",
projectId: "APP"
};

firebase.initializeApp(firebaseConfig);

const db = firebase.firestore();

function register(){

let email=document.getElementById("email").value
let password=document.getElementById("password").value

firebase.auth().createUserWithEmailAndPassword(email,password)
.then(user=>{

db.collection("users").doc(user.user.uid).set({
approved:false
})

alert("waiting for admin approval")

})

}

function login(){

let email=document.getElementById("email").value
let password=document.getElementById("password").value

firebase.auth().signInWithEmailAndPassword(email,password)

}

firebase.auth().onAuthStateChanged(user=>{

if(!user) return

db.collection("users").doc(user.uid).get().then(doc=>{

if(doc.data().approved){

document.getElementById("login").style.display="none"
document.getElementById("chat").style.display="block"

loadMessages()

}else{

document.getElementById("login").style.display="none"
document.getElementById("waiting").style.display="block"

}

})

})

function sendMessage(){

let text=document.getElementById("message").value

db.collection("messages").add({
text:text,
time:Date.now()
})

}

function loadMessages(){

db.collection("messages")
.orderBy("time")
.onSnapshot(snapshot=>{

let html=""

snapshot.forEach(doc=>{
html+= "<p>"+doc.data().text+"</p>"
})

document.getElementById("messages").innerHTML=html

})

}

</script>

</body>
</html>
