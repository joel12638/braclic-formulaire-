# braclic-formulaire-
Passé votre commande nos services vous donnera un résultat satisfaisant 
## 📋 Formulaire de Commande Directe

Pour passer commande directement via WhatsApp, utilisez notre formulaire en ligne :

[📱 Formulaire de Commande BRAClic](https://votre-lien-vers-le-formulaire.com)

### Comment ça fonctionne :

1. Remplissez le formulaire avec vos informations et les détails de votre commande
2. Cliquez sur "Envoyer la commande via WhatsApp"
3. Vous serez redirigé vers WhatsApp avec un message pré-rempli
4. Envoyez le message pour que nous recevions votre commande
5. Nous vous contacterons pour confirmer et planifier la livraison

### Fonctionnalités du formulaire :
- ✅ Validation des champs obligatoires
- ✅ Calcul automatique des quantités
- ✅ Envoi direct vers WhatsApp
- ✅ Interface conviviale et professionnelle
- ✅ Compatible mobile et desktop
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BRAClic - Commande WhatsApp</title>
    <style>
        .braclic-form-container {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            max-width: 800px;
            margin: 30px auto;
            padding: 20px;
            background-color: #f9f9f9;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .braclic-header {
            text-align: center;
            margin-bottom: 25px;
            background: linear-gradient(135deg, #B8860B, #00308F, #8B0000);
            padding: 20px;
            border-radius: 10px;
            color: white;
        }
        .braclic-form-group {
            margin-bottom: 20px;
            background: white;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }
        .braclic-label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #444;
        }
        .braclic-input, .braclic-select, .braclic-textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 6px;
            box-sizing: border-box;
            font-size: 16px;
        }
        .braclic-input:focus, .braclic-select:focus, .braclic-textarea:focus {
            border-color: #B8860B;
            outline: none;
            box-shadow: 0 0 0 3px rgba(184, 134, 11, 0.2);
        }
        .braclic-button {
            background: linear-gradient(135deg, #B8860B, #00308F);
            color: white;
            border: none;
            padding: 16px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 18px;
            font-weight: bold;
            width: 100%;
            margin-top: 15px;
            transition: all 0.3s ease;
        }
        .braclic-button:hover {
            background: linear-gradient(135deg, #daa520, #0040a0);
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
        }
        .braclic-whatsapp-icon {
            vertical-align: middle;
            margin-right: 10px;
            width: 24px;
            height: 24px;
        }
        .braclic-footer {
            text-align: center;
            margin-top: 25px;
            font-size: 14px;
            color: #666;
            padding: 15px;
            background: #f0f0f0;
            border-radius: 8px;
        }
        .braclic-confirmation {
            display: none;
            background: #d4edda;
            color: #155724;
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
            text-align: center;
        }
        .braclic-required {
            color: #e32;
        }
    </style>
</head>
<body>
    <div class="braclic-form-container">
        <div class="braclic-header">
            <h2>BRAClic - Formulaire de Commande</h2>
            <p>Une bière, un clic, un revenu</p>
        </div>

        <div id="braclic-confirmation" class="braclic-confirmation">
            ✅ Votre commande a été envoyée avec succès! Vous allez être redirigé vers WhatsApp.
        </div>

        <form id="braclic-form">
            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-name">Nom complet <span class="braclic-required">*</span></label>
                <input class="braclic-input" type="text" id="braclic-name" required placeholder="Votre nom complet">
            </div>

            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-phone">Numéro de téléphone <span class="braclic-required">*</span></label>
                <input class="braclic-input" type="tel" id="braclic-phone" required placeholder="Votre numéro WhatsApp">
            </div>

            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-product">Produit souhaité <span class="braclic-required">*</span></label>
                <select class="braclic-select" id="braclic-product" required>
                    <option value="">Sélectionnez un produit</option>
                    <option value="Primus">Primus</option>
                    <option value="Mützig">Mützig</option>
                    <option value="Coca-Cola">Coca-Cola</option>
                    <option value="Sprite">Sprite</option>
                    <option value="Fanta">Fanta</option>
                    <option value="eau">Eau</option>
                    <option value="autre">Autre (précisez dans message)</option>
                </select>
            </div>

            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-format">Format <span class="braclic-required">*</span></label>
                <select class="braclic-select" id="braclic-format" required>
                    <option value="">Sélectionnez un format</option>
                    <option value="bouteille">Bouteille</option>
                    <option value="caisse">Caisse</option>
                    <option value="fût">Fût</option>
                </select>
            </div>

            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-quantity">Quantité <span class="braclic-required">*</span></label>
                <input class="braclic-input" type="number" id="braclic-quantity" min="1" required placeholder="Nombre d'unités">
            </div>

            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-address">Adresse de livraison <span class="braclic-required">*</span></label>
                <textarea class="braclic-textarea" id="braclic-address" rows="3" required placeholder="Votre adresse complète (quartier, avenue, numéro)"></textarea>
            </div>

            <div class="braclic-form-group">
                <label class="braclic-label" for="braclic-message">Message supplémentaire (optionnel)</label>
                <textarea class="braclic-textarea" id="braclic-message" rows="2" placeholder="Instructions spéciales, commentaires, ou autre produit"></textarea>
            </div>

            <button class="braclic-button" type="submit">
                <img class="braclic-whatsapp-icon" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgaGVpZ2h0PSI0OCIgd2lkdGg9IjQ4Ij48cGF0aCBmaWxsPSIjZmZmIiBkPSJNNCA0MGw0LTExYy0yLTQtMS04LTMtMTFsMTUtMTNjNSA0IDcgOSA2IDE0bC0yIDhjLTIgNC02IDUtMTAgNGwtMTEtNGgyMHoiLz48cGF0aCBmaWxsPSIjZmZmIiBkPSJNMTMgMTBsLTYgNi0zLTJjMi0zIDUtNiA5LTdsLTUgNmMxIDIgMiA1IDIgN2wtMy0xeiIvPjxwYXRoIGZpbGw9IiM2MGE5NTYiIGQ9Ik0yNCA2QTM4IDM4IDAgMCAwIDYgMjRsNCAxMWMxIDIgNCA0IDcgNGgxMWEzOCAzOCAwIDEgMCAwLTc2eiIvPjxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik0yMiAyNGMtMS0xLTQtMS01IDBsLTQgNGMtMSAxLTIgNC0xIDZsLTQgMWMtMSAwLTEtMi0yLTNsNy03YzIgMiA1IDUgNyA3bC0xLTFjLTEtMS0zLTQtMy02bDQtNGMxLTEgMi0zIDEtNHoiLz48L3N2Zz4=" alt="WhatsApp">
                Envoyer la commande via WhatsApp
            </button>
        </form>

        <div class="braclic-footer">
            <p><strong>BRAClic</strong> - Livraison & Réseau Brahma en 1 Clic</p>
            <p>📞 Tel: +243 859 066 929</p>
            <p>⏰ Livraison rapide dans tout Kinshasa</p>
            <p>💳 Paiement: Cash, Mobile Money, Airtel, Orange, M-Pesa</p>
        </div>
    </div>

    <script>
        document.getElementById('braclic-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Récupérer les valeurs du formulaire
            const name = document.getElementById('braclic-name').value;
            const phone = document.getElementById('braclic-phone').value;
            const product = document.getElementById('braclic-product').value;
            const format = document.getElementById('braclic-format').value;
            const quantity = document.getElementById('braclic-quantity').value;
            const address = document.getElementById('braclic-address').value;
            const message = document.getElementById('braclic-message').value;
            
            // Valider les champs requis
            if (!name || !phone || !product || !format || !quantity || !address) {
                alert("Veuillez remplir tous les champs obligatoires (*)");
                return;
            }
            
            // Afficher la confirmation
            document.getElementById('braclic-confirmation').style.display = 'block';
            
            // Formater le message pour WhatsApp
            const whatsappMessage = `NOUVELLE COMMANDE BRACLIC%0A%0A*Client:* ${encodeURIComponent(name)}%0A*Téléphone:* ${encodeURIComponent(phone)}%0A*Produit:* ${encodeURIComponent(product)}%0A*Format:* ${encodeURIComponent(format)}%0A*Quantité:* ${encodeURIComponent(quantity)}%0A*Adresse de livraison:* ${encodeURIComponent(address)}%0A*Message:* ${encodeURIComponent(message || 'Aucun message')}%0A%0A*Merci de valider cette commande*`;
            
            // Ouvrir WhatsApp avec le message pré-rempli après un court délai
            setTimeout(function() {
                window.open(`https://wa.me/243859066929?text=${whatsappMessage}`, '_blank');
                
                // Réinitialiser le formulaire après envoi
                document.getElementById('braclic-form').reset();
                
                // Cacher le message de confirmation après 5 secondes
                setTimeout(function() {
                    document.getElementById('braclic-confirmation').style.display = 'none';
                }, 5000);
            }, 1500);
        });
    </script>
</body>
</html>
*Note : nos services est disponible 24h / 24 h*
