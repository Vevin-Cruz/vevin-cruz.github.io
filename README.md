<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pooler Indian Association Community Resource Platform</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --primary: #ff6b00;
    --bg: #ffc59c;
    --card: #ff6b00;
    --text: #1e293b;
}

body.dark {
    --primary: #103618;
    --bg: #1c4726;
    --card: #103618;
    --text: #f1f5f9;
}

body {
    margin: 0;
    font-family: 'Inter', sans-serif;
    background: var(--bg);
    color: var(--text);
    transition: 0.3s ease;
}

header {
    background: var(--primary);
    color: white;
    padding: 30px;
    text-align: center;
    position: relative;
}

button {
    padding: 8px 14px;
    border-radius: 8px;
    border: none;
    background: var(--primary);
    color: white;
    cursor: pointer;
    font-weight: 600;
}

.toggle-btn {
    position: absolute;
    right: 20px;
    top: 20px;
    background: white;
    color: var(--primary);
}

body.dark .toggle-btn {
    background: #334155;
    color: white;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 40px 20px;
}

.section-title {
    font-size: 1.5rem;
    margin-bottom: 20px;
}

.controls {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 20px;
}

input, select, textarea {
    padding: 10px;
    border-radius: 8px;
    border: 1px solid #cbd5e1;
}

.card {
    background: var(--card);
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05);
    animation: fadeIn 0.4s ease;
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 8px;
    cursor: pointer;
}

.highlight {
    border-left: 6px solid gold;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 20px;
}

@keyframes fadeIn {
    from {opacity:0; transform:translateY(10px);}
    to {opacity:1; transform:translateY(0);}
}

/* Modal */
.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.8);
    justify-content: center;
    align-items: center;
}

.modal img {
    max-width: 90%;
    max-height: 80%;
    border-radius: 12px;
}

footer {
    text-align: center;
    padding: 20px;
}
</style>
</head>

<body>

<header>
<h1>Pooler Indian Association Community Resource Platform</h1>
<p>Connecting Residents to Local Services & Opportunities in Pooler and nearby</p>
<button class="toggle-btn" onclick="toggleDarkMode()">Dark Mode</button>
</header>

<div class="container">


<section>
<div class="section-title">Search & Filter</div>
<div class="controls">
<input type="text" id="searchInput" placeholder="Search resources..." aria-label="Search Resources">
<select id="categoryFilter">
<option value="all">All Categories</option>
<option value="CCommunity Non-Profits">Community Non-Profits</option>
<option value="Community Competitions">Community Competitions</option>
<option value="Community Event">Community Event</option>
</select>
</div>
<div id="resourceList"></div>
</section>


<section>
<div class="section-title">Featured Resources</div>
<div class="grid" id="highlightSection"></div>
</section>


<section>
<div class="section-title">Submit a Resource</div>
<form id="resourceForm">
<div class="controls">
<input type="text" id="name" placeholder="Resource Name" required>
<input type="text" id="category" placeholder="Category" required>
</div>
<textarea id="description" placeholder="Description" required></textarea>
<br><br>
<input type="file" id="photo" accept="image/*">
<br><br>
<button type="submit">Submit for Approval</button>
</form>
<p id="formMessage"></p>
</section>


<section>
<div class="section-title">Admin Panel</div>
<input type="password" id="adminPass" placeholder="Enter Admin Password">
<button onclick="unlockAdmin()">Unlock</button>
<div id="pendingSection"></div>
</section>

</div>

<div class="modal" id="imageModal" onclick="closeModal()">
<img id="modalImg">
</div>

<footer>
© 2026 Pooler Indian Association Community Resource Platform | TSA Webmaster Project made by 
</footer>

<script>
const ADMIN_PASSWORD = "TSA26";

let resources = JSON.parse(localStorage.getItem("resources")) || [
{name:"Old Savannah City Mission",category:"Community Non-Profit",description:"Volunteering for handing out food for the homeless, with any questions please contact 123-456-7890",featured:true,image:null},
{name:"Diwali Event",category:"Community Event",description:"Diwali event on 8/11/26, please register on Fakeplaceholder.com, with any questions please contact 123-456-7890",featured:true,image:null},
{name:"Soccer Tournament",category:"Community Competition",description:"Soccer Tournament on 10/12/26 please register on Fakeplaceholder.com, with any questions please contact 123-456-7890",featured:true,image:null}
];

let pending = JSON.parse(localStorage.getItem("pending")) || [];

function saveAll(){
localStorage.setItem("resources",JSON.stringify(resources));
localStorage.setItem("pending",JSON.stringify(pending));
}

function displayResources(list){
resourceList.innerHTML="";
list.forEach((r,i)=>{
resourceList.innerHTML+=`
<div class="card">
${r.image?`<img src="${r.image}" alt="${r.name}" onclick="openModal('${r.image}')">`:""}
<h3>${r.name}</h3>
<p><strong>${r.category}</strong></p>
<p>${r.description}</p>
</div>`;
});
}

function displayHighlights(){
highlightSection.innerHTML="";
resources.filter(r=>r.featured).forEach(r=>{
highlightSection.innerHTML+=`
<div class="card highlight">
${r.image?`<img src="${r.image}" alt="${r.name}" onclick="openModal('${r.image}')">`:""}
<h3>${r.name}</h3>
<p>${r.description}</p>
</div>`;
});
}

function filterResources(){
const search=searchInput.value.toLowerCase();
const category=categoryFilter.value;
const filtered=resources.filter(r=>
r.name.toLowerCase().includes(search)&&
(category==="all"||r.category===category)
);
displayResources(filtered);
}

searchInput.addEventListener("input",filterResources);
categoryFilter.addEventListener("change",filterResources);

resourceForm.addEventListener("submit",function(e){
e.preventDefault();
const file=photo.files[0];
if(file){
const reader=new FileReader();
reader.onload=function(){
addPending(reader.result);
};
reader.readAsDataURL(file);
}else{
addPending(null);
}
});

function addPending(imageData){
pending.push({
name:name.value,
category:category.value,
description:description.value,
image:imageData
});
saveAll();
formMessage.textContent="Submitted for admin approval.";
resourceForm.reset();
}

function unlockAdmin(){
if(adminPass.value===ADMIN_PASSWORD){
showPending();
}else{
alert("Incorrect password.");
}
}

function showPending(){
pendingSection.innerHTML="<h3>Pending Submissions</h3>";
pending.forEach((r,i)=>{
pendingSection.innerHTML+=`
<div class="card">
<h4>${r.name}</h4>
<button onclick="approve(${i})">Approve</button>
<button onclick="reject(${i})">Reject</button>
</div>`;
});
}

function approve(i){
resources.push({...pending[i],featured:false});
pending.splice(i,1);
saveAll();
showPending();
displayResources(resources);
}

function reject(i){
pending.splice(i,1);
saveAll();
showPending();
}

function toggleDarkMode(){
document.body.classList.toggle("dark");
localStorage.setItem("darkMode",document.body.classList.contains("dark"));
}

if(localStorage.getItem("darkMode")==="true"){
document.body.classList.add("dark");
}

function openModal(src){
modalImg.src=src;
imageModal.style.display="flex";
}

function closeModal(){
imageModal.style.display="none";
}

displayResources(resources);
displayHighlights();
</script>

</body>
</html>
