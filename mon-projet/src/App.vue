<template>
  <div id="app-container">
    <header>
      <h1>Interface de Gestion</h1>
    </header>

    <main>
      <section id="monitoring">
        <h2>Monitoring des Alertes</h2>
        
        <div v-if="message" class="alert-message">
          {{ message }}
        </div>

        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>Date</th>
              <th>Adresse IP source</th>
              <th>Type d'alerte</th>
              <th>Niveau de sévérité</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="alertes.length === 0">
              <td colspan="6" class="text-center">Aucune alerte pour le moment.</td>
            </tr>
            <tr v-for="alerte in alertes" :key="alerte.id">
              <td>{{ alerte.id }}</td>
              <td>{{ alerte.date }}</td>
              <td>{{ alerte.ip }}</td>
              <td>{{ alerte.type }}</td>
              <td>
                <span :class="'badge ' + alerte.severite.toLowerCase()">
                  {{ alerte.severite }}
                </span>
              </td>
              <td>
                <button class="btn-danger" @click="supprimerAlerte(alerte.id)">Supprimer</button>
              </td>
            </tr>
          </tbody>
        </table>
      </section>

      <section id="configuration">
        <h2>Configuration d'une nouvelle règle / alerte</h2>
        
        <form @submit.prevent="ajouterAlerte">
          <div class="form-row">
            <div class="form-group">
              <label for="port">Port cible (obligatoire)</label>
              <input type="number" id="port" v-model="nouvelleAlerte.port" placeholder="Ex: 8080" required />
            </div>
            
            <div class="form-group">
              <label for="ip">Adresse IP Source</label>
              <input type="text" id="ip" v-model="nouvelleAlerte.ip" placeholder="Ex: 192.168.1.15" />
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="type">Type d'alerte</label>
              <select id="type" v-model="nouvelleAlerte.type">
                <option value="Trafic suspect">Trafic suspect</option>
                <option value="Connexion échouée">Connexion échouée</option>
                <option value="Attaque DDoS">Attaque DDoS</option>
              </select>
            </div>

            <div class="form-group">
              <label for="severite">Niveau de sévérité</label>
              <select id="severite" v-model="nouvelleAlerte.severite">
                <option value="Faible">Faible</option>
                <option value="Moyenne">Moyenne</option>
                <option value="Critique">Critique</option>
              </select>
            </div>
          </div>

          <div class="form-group radio-group">
            <label>Action à effectuer :</label>
            <div>
              <input type="radio" id="autoriser" value="Autoriser" v-model="nouvelleAlerte.action" />
              <label for="autoriser">Autoriser</label>
            </div>
            <div>
              <input type="radio" id="bloquer" value="Bloquer" v-model="nouvelleAlerte.action" />
              <label for="bloquer">Bloquer</label>
            </div>
          </div>

          <button type="submit" class="btn-primary">Ajouter l'alerte</button>
        </form>
      </section>

    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const alertes = ref([
  { id: 1, date: new Date().toLocaleString(), ip: '192.168.0.42', type: 'Trafic suspect', severite: 'Moyenne' }
]);

const compteurId = ref(2);
const message = ref('');

const nouvelleAlerte = ref({
  port: '',
  ip: '',
  type: 'Trafic suspect',
  severite: 'Faible',
  action: 'Bloquer'
});

const ajouterAlerte = () => {
  if (!nouvelleAlerte.value.port) {
    alert("Erreur : Le port est obligatoire !");
    return;
  }

  alertes.value.push({
    id: compteurId.value++,
    date: new Date().toLocaleString(),
    ip: nouvelleAlerte.value.ip || 'Inconnue',
    type: nouvelleAlerte.value.type,
    severite: nouvelleAlerte.value.severite
  });

  message.value = "L'alerte a été ajoutée avec succès !";
  setTimeout(() => {
    message.value = '';
  }, 3000);

  nouvelleAlerte.value.port = '';
  nouvelleAlerte.value.ip = '';
};

const supprimerAlerte = (id) => {
  alertes.value = alertes.value.filter(alerte => alerte.id !== id);
};
</script>

<style scoped>
:global(body) {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #f4f6f9;
  margin: 0;
  padding: 0;
  color: #333;
}

#app-container {
  max-width: 1000px;
  margin: 0 auto;
  padding-bottom: 2rem;
}

header {
  display: flex;
  align-items: center;
  background-color: #2c3e50;
  color: #ecf0f1;
  padding: 1.5rem 2rem;
  border-radius: 0 0 8px 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.logo {
  font-size: 2.5rem;
  margin-right: 1rem;
}

header h1 {
  margin: 0;
  font-size: 1.5rem;
}

section {
  margin-bottom: 2.5rem;
  padding: 0 1.5rem;
}

h2 {
  border-bottom: 2px solid #3498db;
  padding-bottom: 0.5rem;
  color: #2c3e50;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

table, th, td {
  border: 1px solid #ddd;
}

th, td {
  padding: 12px 15px;
  text-align: left;
}

th {
  background-color: #34495e;
  color: white;
  font-weight: 600;
}

tr:nth-child(even) {
  background-color: #f9f9f9;
}

tr:hover {
  background-color: #f1f1f1;
}

.text-center {
  text-align: center;
}

.badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.85em;
  font-weight: bold;
  color: white;
}
.badge.faible { background-color: #2ecc71; }
.badge.moyenne { background-color: #f39c12; }
.badge.critique { background-color: #e74c3c; }

form {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.form-row {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 1rem;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #2c3e50;
}

input[type="text"],
input[type="number"],
select {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.radio-group {
  margin-bottom: 1.5rem;
}
.radio-group div {
  margin-bottom: 0.5rem;
}

button {
  cursor: pointer;
  font-weight: bold;
  border: none;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.btn-primary {
  background-color: #3498db;
  color: white;
  padding: 12px 24px;
  font-size: 1rem;
}

.btn-primary:hover {
  background-color: #2980b9;
}

.btn-danger {
  background-color: #e74c3c;
  color: white;
  padding: 6px 12px;
}

.btn-danger:hover {
  background-color: #c0392b;
}

article {
  background: white;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  border-radius: 6px;
  border-left: 5px solid #3498db;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}

article h3 {
  margin-top: 0;
  color: #2980b9;
}

article a {
  color: #3498db;
  text-decoration: none;
  font-weight: bold;
}

article a:hover {
  text-decoration: underline;
}

.alert-message {
  background-color: #d4edda;
  color: #155724;
  padding: 1rem;
  margin-bottom: 1rem;
  border-radius: 4px;
  border: 1px solid #c3e6cb;
}
</style>