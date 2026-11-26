<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>HERO ARENA</title>
<style>
*{box-sizing:border-box}
body{background:#070714;color:#fff;font-family:Arial,sans-serif;text-align:center;padding:0;margin:0}
.top{background:linear-gradient(90deg,#6a00ff,#00e5ff);padding:12px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:10}
.logo{font-weight:900;font-size:22px;line-height:.9;text-align:left}
.logo small{font-size:10px;letter-spacing:3px;color:#ffe600}
.pill{background:rgba(0,0,0,.35);padding:8px 12px;border-radius:20px;font-weight:900}
.btn-top{background:#fff;color:#6a00ff;width:40px;height:40px;border-radius:50%;border:none;font-size:18px;cursor:pointer}
.banner{background:linear-gradient(135deg,#1a0033,#001a33);margin:12px;border-radius:20px;padding:14px;border:1px solid #6a00ff}
.banner h2{margin:0;font-size:20px}
.banner h2 span{color:#00e5ff}
.bonus{background:linear-gradient(90deg,#ff0055,#ffaa00);margin:0 12px;border-radius:14px;padding:12px;display:flex;justify-content:space-between;align-items:center;text-align:left}
.btn-bonus{background:#fff;color:#ff0055;border:none;padding:10px;border-radius:20px;font-weight:900;cursor:pointer}
.actions{display:flex;gap:8px;padding:12px}
.actions button{flex:1;padding:12px;border:none;border-radius:30px;font-weight:900;color:#fff;font-size:13px;cursor:pointer}
.btn-recharge{background:#00c853}
.btn-retrait{background:#2a2a3a}
.btn-profil{background:linear-gradient(90deg,#ff0055,#ffaa00)}
.tabs{display:flex;gap:8px;padding:0 12px}
.tabs button{flex:1;padding:10px;border-radius:20px;border:1px solid #333;background:#141428;color:#fff;font-weight:900;cursor:pointer}
.tabs button.active{background:#00e5ff;color:#000}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;padding:12px}
.carte{background:#141428;border:1px solid #333;border-radius:20px;padding:12px 6px}
.carte.active{border:2px solid #00e5ff;box-shadow:0 0 20px #00e5ff;transform:translateY(-4px)}
.carte .emoji{font-size:36px}
.carte h3{margin:6px 0;font-size:12px}
.cote-btn{width:100%;padding:10px;background:#fff;color:#000;border:none;border-radius:20px;font-weight:900;cursor:pointer}
.carte.active .cote-btn{background:#00e5ff}
.box{background:#141428;margin:12px;border:1px solid #6a00ff;border-radius:18px;padding:14px;display:none;text-align:left}
input,select{width:100%;padding:12px;border-radius:12px;border:1px solid #444;text-align:center;margin:6px 0;background:#070714;color:#fff;font-size:16px}
.btn-valider{width:100%;padding:13px;background:linear-gradient(90deg,#6a00ff,#00e5ff);color:#fff;border:none;border-radius:30px;font-weight:900;margin-top:6px;cursor:pointer}
.ligne{display:flex;justify-content:space-between;padding:7px 0;border-bottom:1px solid #222}
.ligne b{color:#00e5ff}
.rank{display:flex;justify-content:space-between;padding:9px;background:#070714;border-radius:10px;margin:5px 0;border:1px solid #333}
.rank.me{border:2px solid #00e5ff}
#resultat{background:#141428;margin:12px;border-radius:14px;padding:12px;font-size:14px;min-height:44px}
.histo{background:#141428;margin:12px;border-radius:14px;padding:12px;text-align:left;font-size:13px;padding-bottom:150px}
.coupon{position:fixed;bottom:0;left:0;right:0;background:#141428;border-top:2px solid #6a00ff;padding:12px;text-align:left;border-radius:20px 20px 0 0;z-index:20}
.coupon-top{display:flex;justify-content:space-between;font-weight:900}
.coupon-top span:last-child{color:#00e5ff}
.coupon-mid{display:flex;justify-content:space-between;align-items:center;margin:8px 0}
.coupon-mid input{width:110px}
.gain{color:#00e676;font-weight:900;font-size:20px}
.btn-combat{width:100%;padding:15px;background:linear-gradient(90deg,#ff0055,#ffaa00);color:#fff;border:none;border-radius:30px;font-weight:900;font-size:17px;cursor:pointer}
</style>
</head>
<body>
<div class="top">
  <div class="logo">HERO<br>ARENA<small>✦ NEON LEAGUE ✦</small></div>
  <div style="display:flex;gap:8px;align-items:center">
    <div class="pill">💰 <span id="solde">50000</span> FCFA</div>
    <button class="btn-top" onclick="ouvrirBox('boxProfil')">👤</button>
  </div>
</div>

<div class="banner">
  <h2>⚡ 100 HEROS • <span>QUI VA GAGNER ?</span></h2>
  <p style="color:#bbb;font-size:13px">Choisis ton héros • Mise • Combat • Gagne jusqu'à x100</p>
</div>

<div class="bonus" id="bonusBox">
  <div><b>🎁 BONUS +5000 FCFA</b><br><small>1 seul bonus - Clique pour réclamer</small></div>
  <button class="btn-bonus" onclick="reclamerBonus()">RÉCLAMER</button>
</div>

<div class="actions">
  <button class="btn-recharge" onclick="ouvrirBox('boxRecharge')">💰 RECHARGER</button>
  <button class="btn-retrait" onclick="ouvrirBox('boxRetrait')">🏧 RETRAIT</button>
  <button class="btn-profil" onclick="ouvrirBox('boxProfil')">👤 PROFIL</button>
</div>

<div class="tabs">
  <button id="tabHeros" class="active" onclick="showTab('heros')">🦸 100 HEROS</button>
  <button id="tabClass" onclick="showTab('class')">🏆 CLASSEMENT</button>
  <button id="tabShare" onclick="showTab('share')">📤 PARTAGER</button>
</div>

<div class="box" id="boxRecharge">
  <b>💰 RECHARGE</b>
  <select id="reseauRecharge">
    <option>ORANGE MONEY</option>
    <option>MTN MoMo</option>
    <option>WAVE</option>
    <option>MOOV MONEY</option>
  </select>
  <input type="text" id="numRecharge" placeholder="Ton numéro">
  <input type="number" id="montantRecharge" value="10000">
  <button class="btn-valider" onclick="validerRecharge()">VALIDER</button>
</div>

<div class="box" id="boxRetrait">
  <b>🏧 RETRAIT</b>
  <select id="reseauRetrait">
    <option>ORANGE MONEY</option>
    <option>MTN MoMo</option>
    <option>WAVE</option>
    <option>MOOV MONEY</option>
  </select>
  <input type="text" id="numRetrait" placeholder="Ton numéro">
  <input type="number" id="montantRetrait" value="10000">
  <button class="btn-valider" onclick="validerRetrait()">VALIDER</button>
</div>

<div class="box" id="boxProfil">
  <b>👤 MON PROFIL</b><br>
  Nom :<input type="text" id="inputNom" placeholder="Ex : Koffi">
  Numéro :<input type="text" id="inputNumProfil" placeholder="07 07 07 07 07">
  <button class="btn-valider" onclick="sauverProfil()">VOIR MON PROFIL</button>
  <div id="profilCard" style="display:none;margin-top:10px;background:#070714;padding:12px;border-radius:12px">
    <div style="text-align:center;font-size:48px">🦸</div>
    <div style="text-align:center">
      <b id="profilNomAff" style="color:#00e5ff">-</b><br>
      <span id="profilNumAff" style="color:#aaa">-</span><br>
      <b id="profilNiveau" style="color:#ffe600">⭐ NIVEAU 1</b>
    </div><br>
    <div class="ligne"><span>💰 Solde</span><b id="profilSolde">50000</b></div>
    <div class="ligne"><span>🥊 Combats</span><b id="profilCombats">0</b></div>
    <div class="ligne"><span>🏆 Gagnés</span><b id="profilGagnes">0</b></div>
    <div class="ligne"><span>💀 Perdus</span><b id="profilPerdus">0</b></div>
    <div class="ligne"><span>💰 Total misé</span><b id="profilMise">0</b></div>
    <div class="ligne"><span>💸 Total gagné</span><b id="profilGain">0</b></div>
    <div class="ligne"><span>💰 Rechargé</span><b id="profilRecharge">0</b></div>
    <div class="ligne"><span>🏧 Retiré</span><b id="profilRetrait">0</b></div>
    <div class="ligne"><span>🎁 Bonus</span><b id="profilBonus">Non réclamé</b></div>
  </div>
</div>

<div class="box" id="boxClass" style="display:none">
  <b>🏆 CLASSEMENT</b><br><br>
  <div class="rank"><span>🥇 1. CHAMPION_K</span><b style="color:#ffe600">2 450 000</b></div>
  <div class="rank"><span>🥈 2. SUPER_YAO</span><b>1 870 000</b></div>
  <div class="rank"><span>🥉 3. BATMAN_CI</span><b>1 230 000</b></div>
  <div class="rank"><span>4. ADAM_225</span><b>980 000</b></div>
  <div class="rank"><span>5. HERO_ABIDJAN</span><b>750 000</b></div>
  <div class="rank me"><span>👤 TOI - <span id="rankNom">Sans nom</span></span><b id="rankSolde">50000</b></div>
</div>

<div class="box" id="boxShare" style="display:none">
  <b>📤 PARTAGER</b><br>
  <p style="font-size:14px">Invite tes amis ! Ils reçoivent <b style="color:#ffe600">+5000 FCFA</b> et toi aussi !</p>
  <p style="background:#070714;padding:10px;border-radius:10px">🔗 hero-arena.com/invite/<span id="shareCode">HERO225</span></p>
  <button class="btn-valider" onclick="partager()">📤 PARTAGER WHATSAPP</button>
  <button class="btn-valider" style="background:#fff;color:#000" onclick="copierLien()">📋 COPIER LE LIEN</button>
  <div id="shareMsg" style="color:#00e676;margin-top:8px"></div>
</div>

<div id="zoneHeros"><div class="cards" id="listeCartes"></div></div>
<div id="resultat">👆 Choisis ton héros, mets ta mise en bas et lance le combat !</div>
<div class="histo"><b>📜 HISTORIQUE :</b><div id="listeHisto">Aucun combat...</div></div>

<div class="coupon">
  <div class="coupon-top"><span>🥊 TON PARI</span><span id="choixTxt">Aucun héros choisi</span></div>
  <div class="coupon-mid">
    <div><div style="font-size:12px;color:#aaa">TA MISE</div><input type="number" id="mise" value="5000"></div>
    <div style="text-align:right"><div style="font-size:12px;color:#aaa">GAIN POTENTIEL</div><div class="gain" id="gainPot">0 FCFA</div></div>
  </div>
  <button class="btn-combat" onclick="combattre()">💥 LANCER LE COMBAT</button>
</div>

<script>
let solde=50000,choix="",cote=0,numeroCombat=0,nomJoueur="",numJoueur="",totalMise=0,totalGain=0,totalRecharge=0,totalRetrait=0,nbGagne=0,nbPerdu=0,bonusPris=false,combatEnCours=false;
let noms=["BLACK ADAM","SUPERMAN","BATMAN","ROI DRAGON","TITAN FER","FANTOME","LOUP ROYAL","AIGLE FEU","REINE GLACE","TONNERRE","NINJA","TEMPETE","LAVE","ANGE","DEMON","HULK","SORCIER","PIRATE","SAMOURAI","LION","TIGRE","ELEPHANT","SERPENT","SCORPION","PHENIX","SOLEIL","LUNE","ETOILE","COMETE","ROBOT X","CYBORG","ALIEN","ASTRONAUTE","VIKING","GLADIATEUR","SPARTIATE","CHEVALIER OR","PRINCE FEU","REINE NOIRE","CHASSEUR","BOXEUR","KARATE","LUTTEUR","FOOT","BASKET","MAGICIEN","CLOWN","ZOMBIE","VAMPIRE","LOUP GAROU","MOMIE","SQUELETTE","DRAGON BLANC","DRAGON NOIR","LICORNE","PEGASE","GRIFFON","KRAKEN","REQUIN","BALEINE","FAUCON","CORBEAU","OURS","PANTHERE","ZOULOU","MASSAI","PHARAON","NIL","SORCIERE","FEE","ELF","NAIN","GEANT","TROLL","OGRE","GOBELIN","ORC","ASSASSIN","ESPION","POLICIER","POMPIER","MEDECIN","PROF","PILOTE","CAPITAINE","MARIN","COWBOY","INDIEN","SOLDAT","GENERAL","EMPEREUR","ROI MERS","DIEU GUERRE","DIEU PAIX","SUPER MAMAN","SUPER PAPA","BEBE HERO","GRAND PERE","HERO MASQUE","CHAMPION"];
let emojis=["⚡","🦸","🦇","🐉","🤖","👻","🐺","🦅","❄️","🌩️","🥷","🌪️","🌋","😇","😈","💪","🧙","🏴‍☠️","⚔️","🦁","🐯","🐘","🐍","🦂","🔥","☀️","🌙","⭐","☄️","🦾","🦿","👽","🚀","🪓","🛡️","🏛️","👑","🤴","👸","🏹","🥊","🥋","🤼","⚽","🏀","🪄","🤡","🧟","🧛","🐺","🧟‍♂️","💀","🐲","🐉","🦄","🐴","🦅","🦑","🦈","🐋","🦜","🐦‍⬛","🐻","🐆","🛖","🦒","🏺","🌊","🧹","🧚","🧝","🧔","🧌","👹","👺","👾","👹","🔪","🕵️","👮","🧑‍🚒","👨‍⚕️","👨‍🏫","👨‍✈️","🧑‍✈️","⚓","🤠","🪶","🪖","🎖️","👑","🌊","⚡","🕊️","🦸‍♀️","🦸‍♂️","👶","👴","🎭","🏆"];

let html="";
for(let i=0;i<100;i++){
  html+='<div class="carte" id="carte'+(i+1)+'"><div class="emoji">'+emojis[i]+'</div><h3>'+noms[i]+'</h3><button class="cote-btn" onclick="choisir(\''+noms[i]+'\','+(i+1)+',\'carte'+(i+1)+'\')">'+(i+1)+'.00</button></div>';
}
document.getElementById('listeCartes').innerHTML=html;

function majGain(){
  let m=Number(document.getElementById('mise').value||0);
  document.getElementById('gainPot').innerHTML=Math.floor(m*cote)+" FCFA";
}
document.getElementById('mise').oninput=majGain;

function getNiveau(){
  if(nbGagne>=20)return"⭐ NIVEAU 5 - LEGENDE";
  if(nbGagne>=10)return"⭐ NIVEAU 4 - CHAMPION";
  if(nbGagne>=5)return"⭐ NIVEAU 3 - PRO";
  if(nbGagne>=2)return"⭐ NIVEAU 2 - CONFIRME";
  return"⭐ NIVEAU 1 - DÉBUTANT";
}

function showTab(t){
  document.getElementById('zoneHeros').style.display='none';
  document.getElementById('boxClass').style.display='none';
  document.getElementById('boxShare').style.display='none';
  document.getElementById('tabHeros').classList.remove('active');
  document.getElementById('tabClass').classList.remove('active');
  document.getElementById('tabShare').classList.remove('active');
  if(t=='heros'){
    document.getElementById('zoneHeros').style.display='block';
    document.getElementById('tabHeros').classList.add('active');
  }
  if(t=='class'){
    document.getElementById('boxClass').style.display='block';
    document.getElementById('tabClass').classList.add('active');
    document.getElementById('rankNom').innerHTML=nomJoueur||"Sans nom";
    document.getElementById('rankSolde').innerHTML=solde+" FCFA";
  }
  if(t=='share'){
    document.getElementById('boxShare').style.display='block';
    document.getElementById('tabShare').classList.add('active');
    document.getElementById('shareCode').innerHTML=nomJoueur?nomJoueur.toUpperCase().replace(/ /g,'')+"225":"HERO225";
  }
}

function reclamerBonus(){
  if(bonusPris){document.getElementById('resultat').innerHTML="Déjà réclamé !";return;}
  bonusPris=true;
  solde+=5000;
  document.getElementById('solde').innerHTML=solde;
  document.getElementById('resultat').innerHTML="🎁 BONUS REÇU +5000 FCFA !";
  document.getElementById('bonusBox').innerHTML="<div><b>✅ BONUS RÉCLAMÉ</b></div><span>🎉</span>";
  ajouterHisto("🎁 Bonus +5000");
}

function partager(){
  let txt="Viens jouer HERO ARENA ! +5000 FCFA avec mon lien hero-arena.com/invite/"+(nomJoueur||"HERO225");
  window.open("https://wa.me/?text="+encodeURIComponent(txt),"_blank");
  document.getElementById('shareMsg').innerHTML="✅ WhatsApp ouvert...";
}

function copierLien(){
  let l="hero-arena.com/invite/"+(nomJoueur||"HERO225");
  if(navigator.clipboard){navigator.clipboard.writeText(l);}
  document.getElementById('shareMsg').innerHTML="✅ Lien copié : "+l;
}

function ouvrirBox(id){
  document.getElementById('boxRecharge').style.display='none';
  document.getElementById('boxRetrait').style.display='none';
  document.getElementById('boxProfil').style.display='none';
  document.getElementById(id).style.display='block';
  if(id=='boxProfil'){majProfil();}
}

function sauverProfil(){
  let n=document.getElementById('inputNom').value.trim();
  let num=document.getElementById('inputNumProfil').value.trim();
  if(n.length<2){document.getElementById('resultat').innerHTML="ERREUR : Mets ton nom !";return;}
  if(num.length<8){document.getElementById('resultat').innerHTML="ERREUR : Mets ton numero !";return;}
  nomJoueur=n;
  numJoueur=num;
  document.getElementById('resultat').innerHTML="✅ Bienvenue "+nomJoueur+" !";
  majProfil();
  document.getElementById('profilCard').style.display='block';
}

function majProfil(){
  if(nomJoueur==""){
    document.getElementById('profilNomAff').innerHTML="Pas encore créé";
    document.getElementById('profilNumAff').innerHTML="-";
  }else{
    document.getElementById('profilNomAff').innerHTML=nomJoueur;
    document.getElementById('profilNumAff').innerHTML=numJoueur;
  }
  document.getElementById('profilNiveau').innerHTML=getNiveau();
  document.getElementById('profilSolde').innerHTML=solde+" FCFA";
  document.getElementById('profilCombats').innerHTML=numeroCombat;
  document.getElementById('profilGagnes').innerHTML=nbGagne;
  document.getElementById('profilPerdus').innerHTML=nbPerdu;
  document.getElementById('profilMise').innerHTML=totalMise+" FCFA";
  document.getElementById('profilGain').innerHTML=totalGain+" FCFA";
  document.getElementById('profilRecharge').innerHTML=totalRecharge+" FCFA";
  document.getElementById('profilRetrait').innerHTML=totalRetrait+" FCFA";
  document.getElementById('profilBonus').innerHTML=bonusPris?"✅ Réclamé":"Non réclamé";
  if(nomJoueur!=""){document.getElementById('profilCard').style.display='block';}
}

function validerRecharge(){
  let r=document.getElementById('reseauRecharge').value;
  let num=document.getElementById('numRecharge').value.trim();
  let m=Number(document.getElementById('montantRecharge').value);
  if(num.length<8){document.getElementById('resultat').innerHTML="ERREUR : Mets ton numero !";return;}
  if(m<=0){document.getElementById('resultat').innerHTML="ERREUR : Mets un montant !";return;}
  document.getElementById('resultat').innerHTML="⏳ Recharge en cours...";
  setTimeout(function(){
    solde+=m;
    totalRecharge+=m;
    document.getElementById('solde').innerHTML=solde;
    document.getElementById('resultat').innerHTML="✅ RECHARGE +"+m+" FCFA";
    document.getElementById('boxRecharge').style.display='none';
    ajouterHisto("💰 Recharge "+r+" +"+m);
  },2000);
}

function validerRetrait(){
  let r=document.getElementById('reseauRetrait').value;
  let num=document.getElementById('numRetrait').value.trim();
  let m=Number(document.getElementById('montantRetrait').value);
  if(num.length<8){document.getElementById('resultat').innerHTML="ERREUR : Mets ton numero !";return;}
  if(m>solde){document.getElementById('resultat').innerHTML="ERREUR : Tu n'as que "+solde;return;}
  if(m<1000){document.getElementById('resultat').innerHTML="ERREUR : Minimum 1000 !";return;}
  document.getElementById('resultat').innerHTML="⏳ Retrait en cours...";
  setTimeout(function(){
    solde-=m;
    totalRetrait+=m;
    document.getElementById('solde').innerHTML=solde;
    document.getElementById('resultat').innerHTML="✅ RETRAIT "+m+" envoyé";
    document.getElementById('boxRetrait').style.display='none';
    ajouterHisto("🏧 Retrait "+r+" -"+m);
  },2000);
}

function choisir(nom,c,idCarte){
  choix=nom;
  cote=c;
  let all=document.getElementsByClassName('carte');
  for(let i=0;i<all.length;i++){all[i].classList.remove('active');}
  document.getElementById(idCarte).classList.add('active');
  document.getElementById('choixTxt').innerHTML=nom+" @ "+c;
  document.getElementById('resultat').innerHTML="Tu as choisi <b>"+nom+"</b> @ "+c;
  majGain();
}

function ajouterHisto(t){
  numeroCombat++;
  let l=document.getElementById('listeHisto');
  if(numeroCombat==1){l.innerHTML="";}
  l.innerHTML=numeroCombat+". "+t+"<br>"+l.innerHTML;
}

function combattre(){
  if(combatEnCours)return;
  let mise=Number(document.getElementById('mise').value);
  if(choix==""){document.getElementById('resultat').innerHTML="ERREUR : Choisis ton héros !";return;}
  if(mise<=0){document.getElementById('resultat').innerHTML="ERREUR : Mets une mise !";return;}
  if(mise>solde){document.getElementById('resultat').innerHTML="ERREUR : Pas assez ! Recharge !";return;}

  combatEnCours=true;
  solde-=mise;
  totalMise+=mise;
  document.getElementById('solde').innerHTML=solde;
  document.getElementById('resultat').innerHTML="🥊 COMBAT EN COURS...";

  let idxAdversaire=Math.floor(Math.random()*noms.length);
  let adversaire=noms[idxAdversaire];
  let probVictoire=Math.max(0.05,1/(cote*1.15));
  let gagne=Math.random()<probVictoire;

  setTimeout(function(){
    if(gagne){
      let gain=Math.floor(mise*cote);
      solde+=gain;
      totalGain+=gain;
      nbGagne++;
      document.getElementById('solde').innerHTML=solde;
      document.getElementById('resultat').innerHTML="🏆 VICTOIRE ! <b>"+choix+"</b> bat <b>"+adversaire+"</b> ! Gain : <b style='color:#00e676'>+"+gain+" FCFA</b>";
      ajouterHisto("🏆 Victoire "+choix+" vs "+adversaire+" (+"+gain+")");
    }else{
      nbPerdu++;
      document.getElementById('resultat').innerHTML="💀 DÉFAITE ! <b>"+adversaire+"</b> bat <b>"+choix+"</b> (-"+mise+" FCFA)";
      ajouterHisto("💀 Défaite "+choix+" vs "+adversaire+" (-"+mise+")");
    }
    majProfil();
    combatEnCours=false;
  },1200);
}
</script>
</body>
</html> 
