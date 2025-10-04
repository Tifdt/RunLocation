<meta name='viewport' content='width=device-width, initial-scale=1'/><!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🚀 LA Chambre SECRÈTE - Île de la Réunion | Expérience Unique</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            background: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 40px 0;
            text-align: center;
            border-radius: 20px;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .main-title {
            font-size: 3rem;
            margin-bottom: 10px;
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 0 30px rgba(255, 107, 107, 0.3);
        }

        .subtitle {
            font-size: 1.4rem;
            opacity: 0.9;
            color: #feca57;
        }

        .secret-badge {
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            color: black;
            padding: 10px 20px;
            border-radius: 25px;
            font-weight: bold;
            display: inline-block;
            margin: 15px 0;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 40px;
        }

        .photo-gallery {
            background: rgba(255, 255, 255, 0.95);
            padding: 25px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            backdrop-filter: blur(10px);
        }

        .main-photo {
            width: 100%;
            height: 300px;
            background: linear-gradient(45deg, #667eea, #764ba2);
            border-radius: 15px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            position: relative;
            overflow: hidden;
        }

        .main-photo::before {
            content: "🎬 PHOTO EXCLUSIVE - Demandez le code secret !";
            position: absolute;
            background: rgba(0,0,0,0.8);
            padding: 10px;
            border-radius: 10px;
        }

        .photo-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
        }

        .photo-placeholder {
            height: 100px;
            background: linear-gradient(45deg, #f093fb, #f5576c);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.8rem;
            text-align: center;
            padding: 5px;
            transition: transform 0.3s;
        }

        .photo-placeholder:hover {
            transform: scale(1.05);
        }

        .details {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            backdrop-filter: blur(10px);
        }

        .price-tag {
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            color: black;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            margin-bottom: 25px;
            font-weight: bold;
            border: 3px solid #333;
        }

        .price {
            font-size: 2.5rem;
            font-weight: bold;
        }

        .features {
            margin: 25px 0;
        }

        .feature-item {
            display: flex;
            align-items: center;
            margin-bottom: 12px;
            padding: 10px;
            background: rgba(255, 255, 255, 0.7);
            border-radius: 8px;
            transition: transform 0.3s;
        }

        .feature-item:hover {
            transform: translateX(10px);
            background: rgba(255, 255, 255, 0.9);
        }

        .feature-icon {
            width: 30px;
            margin-right: 15px;
            font-size: 1.3rem;
        }

        .highlight {
            background: linear-gradient(45deg, #4facfe, #00f2fe);
            padding: 25px;
            border-radius: 15px;
            margin: 25px 0;
            color: white;
            border: 2px solid white;
            position: relative;
            overflow: hidden;
        }

        .highlight::before {
            content: "⚡";
            position: absolute;
            top: 10px;
            right: 10px;
            font-size: 2rem;
            opacity: 0.3;
        }

        .mystery-box {
            background: linear-gradient(45deg, #667eea, #764ba2);
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            color: white;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px dashed #feca57;
        }

        .mystery-box:hover {
            transform: scale(1.02);
            border-style: solid;
        }

        .booking-section {
            background: rgba(0, 0, 0, 0.8);
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            margin-bottom: 40px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .btn {
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            color: black;
            padding: 20px 40px;
            border: none;
            border-radius: 50px;
            font-size: 1.3rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            margin: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn:hover {
            transform: scale(1.1);
            box-shadow: 0 0 30px rgba(255, 107, 107, 0.5);
        }

        .exclusive-offer {
            background: linear-gradient(45deg, #f093fb, #f5576c);
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            color: white;
            text-align: center;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: rgba(0, 0, 0, 0.8);
            color: white;
            border-radius: 20px;
            margin-top: 40px;
            backdrop-filter: blur(10px);
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .main-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="secret-badge">🚨 ANNEXE SECRÈTE DÉCOUVERTE 🚨</div>
            <h1 class="main-title">LA CHAMBRE MYSTÈRE</h1>
            <p class="subtitle">Plus qu'une location... Une EXPÉRIENCE dont vous serez le héros !</p>
            <div class="secret-badge">🎬 Vidéo Projecteur 4K + Passage Secret Inclus</div>
        </header>

        <div class="main-content">
            <div class="photo-gallery">
                <div class="main-photo">
                    <!-- Photo protégée par mystère -->
                </div>
                <div class="photo-grid">
                    <div class="photo-placeholder">🔒 Chambre Mystère</div>
                    <div class="photo-placeholder">🎬 Cinéma Privé</div>
                    <div class="photo-placeholder">🛋️ Espace Détente</div>
                    <div class="photo-placeholder">🔮 Passage Secret</div>
                    <div class="photo-placeholder">🚗 Accès Rapide sur l'Île</div>
                    <div class="photo-placeholder">🏊 Piscine</div>
                </div>
            </div>

            <div class="details">
                <div class="price-tag">
                    <div class="price">400€</div>
                    <div>2 SEMAINES - Équipements EXCLUSIFS inclus</div>
                    <div style="font-size: 0.9rem; margin-top: 10px;">⚠️ Seulement 2 créneaux disponibles par mois</div>
                </div>

                <div class="highlight">
                    <h3>🚀 POURQUOI NOUS SOMMES UNIQUES ?</h3>
                    <p><strong>🎬 Cinéma maison 4K</strong> - Projecteur HD + enceintes surround pour vos soirées après le volcan 🌋</p>
                    <p><strong>🔮 Passage secret</strong> - Accédez à votre chambre comme dans un film d'aventure !</p>
                    <p><strong>🎁 Kit surprises</strong> - Cadeau de bienvenue avec spécialités locales</p>
                </div>

                <div class="mystery-box" onclick="revealSecret()">
                    <h3>🕵️‍♂️ CLIQUEZ POUR DES INDICES EXCLUSIFS...</h3>
                    <p><em>Le passage secret se cache dans les hauteurs...</em></p>
                </div>

                <div class="features">
                    <div class="feature-item">
                        <span class="feature-icon">🛏️</span>
                        <span>Lit double/simple confortable</span>
                    </div>
                    <div class="feature-item">
                        <span class="feature-icon">🎬</span>
                        <span>Projecteur 4K + Netflix/Disney+ inclus</span>
                    </div>
                    <div class="feature-item">
                        <span class="feature-icon">🔮</span>
                        <span>Passage secret personnalisé (notre exclusivité)</span>
                    </div>
                    <div class="feature-item">
                        <span class="feature-icon">🏊</span>
                        <span>Terrasse avec piscine et vue jardin tropical</span>
                    </div>
                    <div class="feature-item">
                        <span class="feature-icon">🍹</span>
                        <span>Kit bienvenue : rhum arrangé + fruits locaux</span>
                    </div>
                    <div class="feature-item">
                        <span class="feature-icon">🚗</span>
                        <span>Accès rapide à tous les sites de l'île</span>
                    </div>
                </div>

                <div class="exclusive-offer">
                    ⚡ OFFRE FLASH : Réservation > 3 semaines = 1 journée GRATUITE de guide local !
                </div>
            </div>
        </div>

        <div class="booking-section">
            <h2 style="color: #feca57; margin-bottom: 20px;">🚀 PRÊT POUR L'AVENTURE ?</h2>
            <p style="color: white; margin-bottom: 20px; font-size: 1.2rem;">
                Seulement 4 personnes par mois vivent cette expérience... <br>
                <strong>Serez-vous l'une d'elles ?</strong>
            </p>
            
            <button class="btn" onclick="showContactInfo()">
                🔥 DEVENIR EXPLORATEUR
            </button>
            
            <p style="color: #feca57; margin-top: 20px; font-size: 0.9rem;">
                ⏳ Dernière chambre disponible pour le mois prochain...
            </p>
        </div>
    </div>

    <footer>
        <div class="container">
            <p>&copy; 2025 - L'Expérience Réunionnaise Unique - Tous droits réservés</p>
            <p style="font-size: 0.8rem; margin-top: 10px; opacity: 0.7;">
                PS : La plupart des voyageurs ne découvriront jamais cette annonce... Vous avez de la chance !
            </p>
        </div>
    </footer>

    <script>
        function showContactInfo() {
            const message = `🏝️ BIENVENUE EXPLORATEUR ! 🏝️

📞 Votre guide : Florian - 06 29 72 12 24
📧 florian.folio97400@gmail.com

🎁 En mentionnant "CHAMBRE SECRÈTE", recevez :
• 1 surprise locale exclusive
• Accès prioritaire aux dates
• Guide des spots cachés de l'île

Prêt pour l'aventure ? 🚀`;
            
            alert(message);
            
            if(/Android|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent)) {
                if(confirm("📞 Appeler l'aventurier Florian maintenant ?")) {
                    window.location.href = "tel:+33629721224";
                }
            }
        }

        function revealSecret() {
            const hints = [
                "📚 INDICE : Le secret se niche parmi les livres... mais pas n'importe lesquels",
                "🌌 PETIT INDICE : Pour le trouver, il faut monter... bien plus haut que vous ne pensez",
                "🤫 MYSTÈRE : Certains l'ont cherché pendant des jours... d'autres l'ont trouvé au bout de 2 minutes",
                "🎭 INDICE EXCLUSIF : La réponse se cache derrière un mur... qui n'en est pas vraiment un"
            ];
            
            const randomHint = hints[Math.floor(Math.random() * hints.length)];
            alert(`🔍 INDICE MYSTÈRE :\n\n${randomHint}\n\nÀ vous de jouer les détectives ! 🕵️‍♂️`);
        }

        // Effet de suspense au chargement
        document.addEventListener('DOMContentLoaded', function() {
            setTimeout(() => {
                alert("🌟 BIENVENUE DANS L'EXPÉRIENCE UNIQUE !\n\nVous venez de découvrir l'une des locations les plus secrètes de La Réunion...");
            }, 1000);
        });
    </script>
</body>
</html>
