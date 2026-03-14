# EDUCATEURS-LMT
Logiciel de gestion pour Éducateurs

<html lang="fr">

<head>

<meta charset="UTF-8">
<title>Logiciel Educateur - Vie Scolaire</title>

<style>

body{
font-family:Arial;
background:#eef2f7;
margin:0;
}

header{
background:#1e3799;
color:white;
text-align:center;
padding:15px;
}

.container{
padding:20px;
}

.card{
background:white;
padding:15px;
margin-bottom:20px;
border-radius:8px;
box-shadow:0 0 6px rgba(0,0,0,0.2);
}

table{
width:100%;
border-collapse:collapse;
margin-top:10px;
}

th,td{
border:1px solid #ddd;
padding:8px;
text-align:center;
}

th{
background:#1e3799;
color:white;
}

input,select{
padding:6px;
margin:4px;
}

button{
padding:8px;
background:#27ae60;
border:none;
color:white;
cursor:pointer;
border-radius:5px;
}

</style>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.29/jspdf.plugin.autotable.min.js"></script>

</head>

<body>

<header>

<h2>VIE SCOLAIRE - EDUCATUR</h2>
<p>Gestion discipline et absences élèves</p>

</header>

<div class="container">

<div class="card">

<h3>Déclaration Incident Élève</h3>

<input type="text" id="eleve" placeholder="Nom élève">

<select id="classe">

<option>6e1</option>
<option>6e2</option>
<option>6e3</option>
<option>6e4</option>
<option>6e5</option>
<option>6e6</option>
<option>5e1</option>
<option>5e2</option>
<option>5e3</option>
<option>5e4</option>
<option>5e5</option>
<option>5e6</option>
<option>4e1</option>
<option>4e2</option>
<option>4e3</option>
<option>4e4</option>
<option>4e5</option>
<option>4e6</option>
<option>3e1</option>
<option>3e2</option>
<option>3e3</option>
<option>3e4</option>
<option>3e5</option>
<option>3e6</option>
<option>3e7</option>
<option>3e8</option>
<option>2ndeA1</option>
<option>2ndeA2</option>
<option>2ndeC1</option>
<option>2ndeC2</option>
<option>2ndeC3</option>
<option>2ndeC4</option>
<option>2ndeC5</option>
<option>1èreA</option>
<option>1èreC</option>
<option>1èreD1</option>
<option>1èreD2</option>
<option>1èreD3</option>
<option>1èreD4</option>
<option>1èreD5</option>
<option>TleA</option>
<option>TleC</option>
<option>TleD1</option>
<option>TleD2</option>
<option>TleD3</option>
<option>TleD4</option>
<option>TleD5</option>

</select>

<select id="incident">

<option>Retard</option>
<option>Absence</option>
<option>Indiscipline</option>
<option>Coiffure</option>
<option>Bagarre/Violence/Injures</option>
<option>Détention/Usage de téléphone</option>
<option>Détention d'objet illicite</option>
<option>Fraude</option>
<option>Non respect du règlement intérieur</option>

</select>

<input type="text" id="parent" placeholder="Téléphone parent">

<input type="text" id="educateur" placeholder="Nom éducateur">

<button onclick="ajouterIncident()">Enregistrer</button>

<table id="tableIncident">

<tr>
<th>Élève</th>
<th>Classe</th>
<th>Matricule</th>
<th>Incident</th>
<th>Parent</th>
<th>Éducateur</th>
<th>Convocation Parent</th>
</tr>

</table>

<br>

<button onclick="genererRapport()">Générer Rapport PDF</button>

</div>

</div>

<script>

function envoyerZapier(eleve,classe, matricule,incident,parent,educateur){

fetch("https://hooks.zapier.com/hooks/catch/26820328/ux7u9uu/",{

method:"POST",

headers:{
"Content-Type":"application/json"
},

body:JSON.stringify({

eleve:eleve,
classe:classe,
matricule:matricule,
incident:incident,
parent:parent,
educateur:educateur,
date:new Date().toLocaleDateString(),
heure:new Date().toLocaleTimeString()

})

})

}

function envoyerWhatsAppParent(parent,eleve,matricule,incident,educateur){

let message="Bonjour M/Mme parent de l'élève: "+eleve+", "matricule", votre enfant a été signalé(é) pour : "+incident+
". Merci de vous présenter à mon bureau. Educateur : "+educateur

window.open("https://wa.me/"+parent+"?text="+encodeURIComponent(message))

}

function envoyerWhatsAppIE(eleve,classe,matricule,incident,educateur){

let numeroIE="2250700000000"

let message="Notification Vie Scolaire : "+
" Élève "+eleve+
" Classe "+classe+
" Matricule "+matricule+
" Incident "+incident+
" Educateur "+educateur

window.open("https://wa.me/"+numeroIE+"?text="+encodeURIComponent(message))

}

function ajouterIncident(){

let eleve=document.getElementById("eleve").value
let classe=document.getElementById("classe").value
let 
matricule=document.getElementById("matricule").value
let incident=document.getElementById("incident").value
let parent=document.getElementById("parent").value
let educateur=document.getElementById("educateur").value

let table=document.getElementById("tableIncident")

let row=table.insertRow()

row.insertCell(0).innerHTML=eleve
row.insertCell(1).innerHTML=classe
row.insertCell(2).innerHTML=matricule
row.insertCell(3).innerHTML=incident
row.insertCell(4).innerHTML=parent
row.insertCell(5).innerHTML=educateur

row.insertCell(5).innerHTML="<button onclick='envoyerWhatsAppParent(\""+parent+"\",\""+eleve+"\",\""+matricule+"\",\""+incident+"\",\""+educateur+"\")'>WhatsApp</button>"

envoyerZapier(eleve,classe,matricule,incident,parent,educateur)

envoyerWhatsAppIE(eleve,classe,matricule,incident,educateur)

}

function genererRapport(){

const { jsPDF } = window.jspdf

let doc=new jsPDF()

doc.text("RAPPORT VIE SCOLAIRE",20,20)

let data=[]

let rows=document.querySelectorAll("#tableIncident tr")

for(let i=1;i<rows.length;i++){

let c=rows[i].children

data.push([
c[0].innerText,
c[1].innerText,
c[2].innerText,
c[3].innerText,
c[4].innerText,
c[5].innerText
])

}

doc.autoTable({

head:[["Élève","Classe","Matricule","Incident","Parent","Éducateur"]],
body:data,
startY:30

})

doc.save("rapport_vie_scolaire.pdf")

}

</script>

</body>
</html>
