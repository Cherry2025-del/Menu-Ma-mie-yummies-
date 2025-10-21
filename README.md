<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Yummies - Menu</title>
  <style>
    :root{--violet:#6b21a8;--light:#f7f4fb}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;margin:0;background:var(--light);color:#111}
    .container{max-width:980px;margin:24px auto;padding:16px}
    header{display:flex;align-items:center;gap:12px;justify-content:center;flex-direction:column}
    header img{width:84px;height:84px;border-radius:12px;object-fit:contain}
    h1{color:var(--violet);margin:8px 0;text-align:center}
    section{background:#fff;border-radius:12px;padding:16px;margin:14px 0;box-shadow:0 6px 18px rgba(0,0,0,0.06)}
    h2{color:var(--violet);margin:0 0 12px 0}
    ul{padding-left:18px;margin:6px 0}
    li{margin:6px 0;cursor:pointer}
    li:hover{color:var(--violet)}
    .day{margin-bottom:12px}
    .modal-back{position:fixed;inset:0;background:rgba(0,0,0,0.45);display:flex;align-items:center;justify-content:center}
    .modal{background:#fff;padding:18px;border-radius:12px;width:320px;max-width:90%}
    .btn{border:none;padding:10px 14px;border-radius:10px;cursor:pointer}
    .btn-v{background:var(--violet);color:#fff}
    .btn-g{background:#eee;color:#111}
    .small{font-size:13px;color:#666;margin-top:10px}
    footer{text-align:center;color:#666;font-size:13px;margin-top:18px}
    @media(min-width:700px){ header{flex-direction:row} }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <!-- remplace /logo.png par ton image (ou un URL absolu) -->
      <img id="logo" src="/logo.png" alt="Logo CJDC (remplace /logo.png si besoin)" />
      <div>
        <h1>🍽️ Yummies - Menu</h1>
        <div style="text-align:center;color:#666">Commande WhatsApp : +223 72 91 0000</div>
      </div>
    </header>

    <main id="main"></main>

    <footer>© Yummies - Menu interactif</footer>
  </div>

  <script>
    // numéro WhatsApp (format international sans +)
    const PHONE = "22372910000";

    const menu = {
      "Plat du jour": {
        Lundi: ["Yassa poulet : 3000f", "Fakoye : 3000f"],
        Mardi: ["Maffé : 3000f", "Thiep poisson ou poulet : 3000f"],
        Mercredi: ["Saga saga : 3000f", "Sauce tomate : 3000f"],
        Jeudi: ["Woudjila : 3000f", "Atieké : 3000f"],
        Vendredi: ["Tôt : 3000f", "Tiep poisson ou poulet : 3000f"]
      },
      "Sandwichs": [
        "Sandwich viande haché : 1000f",
        "Sandwich poulet : 2000f",
        "Sandwich Thon : 2000f",
        "Sandwich foie : 2000f",
        "Sandwich rognon : 2000f",
        "Sandwich Steak : 1500f"
      ],
      "Shawarmas": ["Shawarma poulet : 2500f", "Shawarma bœuf : 2000f"],
      "Tacos": ["Tacos viande : 2500f", "Le régal : 3500f", "Tacos yummies : 4500f"],
      "Burgers": ["Burger smile : 3000f", "Burger chicken Masala : 3000f", "Burger yummies : 4000f"]
    };

    const main = document.getElementById("main");

    // Générer le HTML du menu (une seule page)
    Object.entries(menu).forEach(([family, items]) => {
      const sec = document.createElement("section");
      const h2 = document.createElement("h2");
      h2.textContent = family;
      sec.appendChild(h2);

      if (family === "Plat du jour") {
        Object.entries(items).forEach(([day, dishes]) => {
          const dayDiv = document.createElement("div");
          dayDiv.className = "day";
          const dh = document.createElement("h3");
          dh.textContent = day;
          dh.style.margin = "6px 0";
          dayDiv.appendChild(dh);
          const ul = document.createElement("ul");
          dishes.forEach(d => {
            const li = document.createElement("li");
            li.textContent = d;
            li.onclick = () => openModal(d, family);
            ul.appendChild(li);
          });
          dayDiv.appendChild(ul);
          sec.appendChild(dayDiv);
        });
      } else {
        const ul = document.createElement("ul");
        items.forEach(d => {
          const li = document.createElement("li");
          li.textContent = d;
          li.onclick = () => openModal(d, family);
          ul.appendChild(li);
        });
        sec.appendChild(ul);
      }

      main.appendChild(sec);
    });

    // Modal dynamique
    function openModal(dish, family) {
      // Créer overlay
      const overlay = document.createElement("div");
      overlay.className = "modal-back";
      overlay.onclick = (e) => { if (e.target === overlay) closeModal(overlay); };

      const modal = document.createElement("div");
      modal.className = "modal";

      const title = document.createElement("div");
      title.innerHTML = "<strong>Commander :</strong><div style='margin-top:8px'>" + dish + "</div>";
      modal.appendChild(title);

      const q = document.createElement("p");
      q.textContent = "Souhaitez-vous être livré ou manger sur place ?";
      q.style.marginTop = "12px";
      modal.appendChild(q);

      const btnWrap = document.createElement("div");
      btnWrap.style.display = "flex";
      btnWrap.style.gap = "10px";
      btnWrap.style.justifyContent = "center";
      btnWrap.style.marginTop = "12px";

      const bLiv = document.createElement("button");
      bLiv.className = "btn btn-v";
      bLiv.textContent = "Livraison";
      bLiv.onclick = () => {
        sendWhatsApp(dish, family, "livraison");
        closeModal(overlay);
      };

      const bPlace = document.createElement("button");
      bPlace.className = "btn btn-g";
      bPlace.textContent = "Sur place";
      bPlace.onclick = () => {
        sendWhatsApp(dish, family, "surplace");
        closeModal(overlay);
      };

      btnWrap.appendChild(bLiv);
      btnWrap.appendChild(bPlace);
      modal.appendChild(btnWrap);

      const note = document.createElement("div");
      note.className = "small";
      note.innerHTML = "Si vous choisissez livraison, après l'ouverture de WhatsApp, envoyez votre position via le bouton <strong>📎</strong> → <em>Localisation</em>.";
      modal.appendChild(note);

      const cancel = document.createElement("div");
      cancel.style.textAlign = "center";
      const aCancel = document.createElement("button");
      aCancel.className = "small";
      aCancel.style.background = "none";
      aCancel.style.border = "none";
      aCancel.style.color = "#d33";
      aCancel.style.marginTop = "10px";
      aCancel.textContent = "Annuler";
      aCancel.onclick = () => closeModal(overlay);
      cancel.appendChild(aCancel);
      modal.appendChild(cancel);

      overlay.appendChild(modal);
      document.body.appendChild(overlay);
    }

    function closeModal(node) {
      if (node && node.parentNode) node.parentNode.removeChild(node);
    }

    function sendWhatsApp(dish, family, mode) {
      let msg = `Bonjour, je souhaite commander: ${dish} (${family}).`;
      if (mode === "livraison") {
        msg += " Je choisis la livraison. Merci de me répondre et je vais envoyer ma localisation.";
      } else {
        msg += " Je viendrai manger sur place.";
      }
      const url = "https://api.whatsapp.com/send?phone=" + PHONE + "&text=" + encodeURIComponent(msg);
      window.open(url, "_blank");
    }
  </script>
</body>
</html>
