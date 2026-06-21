<script>
export default {
  name: 'maPremiere',
  data() {
    return {
        id :2,
        port: '',
        ipSource: '',
        type: 'Intrusion',
        severite: 'Faible',
        action: ''
    };
},
    methods: {
        ajouterLigne(event) {
            event.preventDefault()

            if (!this.severite) {
                alert("Sévérité manquante");
                return;
            }
            if (!this.type) {
                alert("Type d'alerte manquant");
                return;
            }

            if (this.port.length != 4) {
                alert("Port incorrect");
                return;
            }

            var parts = this.ipSource.split(".");
            if (parts.length != 4) {
                alert("Adresse IP incorrecte");
                return;
            }
            for (var i = 0; i < parts.length; i++) {
                var part = parseInt(parts[i]);
                if (isNaN(part) || part < 0 || part > 255) {
                    alert("Adresse IP incorrecte");
                    return;
                }
            }
            //Test si ça marche
            alert("Règle ajoutée avec succès!");
console.log({
  port: this.port,
  ipSource: this.ipSource,
  type: this.type,
  severite: this.severite,
  action: this.action
});
        }
    }
}

</script>

<template>
    <title>Serveur de sécurité - Monitoring</title>
    <body>
        <div class = "titre">
            
            <h1>Serveur de sécurité - Monitoring</h1>
        </div>
        <h2>Alertes de sécurité </h2>
        <table id = "tableauAlertes">
            <thead> 
                <tr><th>ID</th><th>Date</th><th>Adresse IP Source</th><th>Type d'alerte</th><th>Niveau de sévérité</th></tr>
            </thead>
            <tbody>
                <tr><td>1</td><td>03/05/2026</td><td>192.168.1.10</td><td>Intrusion</td><td>Élevée</td></tr>
            </tbody>
        </table>

        <h2>Ajouter une règle</h2>
            <form>
                <div >
                    <label>Port :</label>
                    <input type = "text" v-model = "port" required>
                    <br>
                </div>
                <div>
                    <label>IP source :</label>
                    <input type = "text" v-model = "ipSource" required>
                    <br>
                </div>
                <div>
                    <label>Type:</label>
                    <select v-model = "type">
                        <option>Intrusion</option>
                        <option>Scan de Port</option>
                    </select>
                    <br>
                </div>
                <div>
                    <label>Sévérité :</label>
                    <select v-model = "severite">
                        <option>Faible</option>
                        <option>Moyenne</option>
                        <option>Élevée</option>
                    </select>
                    <br>
                </div>
                <br>
                <div>
                    <label>Action :</label>
                    <br>
                    <div id = "action">
                        <label for="Autoriser">Autoriser</label>
                        <input type = "radio" value = "Autoriser" id = "Autoriser" v-model = "action">
                        <label for="Bloquer">Bloquer</label>
                        <input type = "radio" value = "Bloquer" id = "Bloquer" v-model = "action">
                    </div>
                    
                </div>
                
                <button type = "submit" @click="ajouterLigne">Ajouter</button>
            </form>
        
        <h2>Veille sécurité</h2>
        <article>
            <h3> Nouvelle faille détectée</h3>
            <p>Une vulnérabilité critique a été identifiée sur certains serveurs web.</p>
            <a href="">Lire le rapport</a>
        </article>
        <br>
        <article>
            <h3>Mise à jour de sécurité</h3>
            <p>Un correctif important est disponible pour les systèmes Linux.</p>
            <a href="">Voir les détails</a>
        </article>
    </body>
</template>

<style>
</style>