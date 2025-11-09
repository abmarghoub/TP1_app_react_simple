#  TP 1 : Création d'une application React simple (Composants et Props)

---

### Réalisé par

**Abla MARGHOUB**

### Encadré par

**Pr. Mohamed LACHGAR**

### Module

**Développement et Design Web**

### Établissement

**École Normale Supérieure - Université Cadi Ayyad**

---

## 1.  Objectif du TP

- Initialiser un projet React avec **Create React App**  
- Créer et intégrer des **composants fonctionnels** utilisant **JSX**  
- Transmettre des données entre composants via les **props** et les valider avec **PropTypes**  
- Structurer efficacement une petite application React  

---
## 2. Architecture du TP

### 2.1 Stack technologique

| Technologie | Description |
|--------------|-------------|
| **React.js** | Bibliothèque JavaScript pour la création d’interfaces utilisateur |
| **Node.js** | Environnement d’exécution JavaScript nécessaire pour exécuter React |
| **npm** | Gestionnaire de paquets utilisé pour installer les dépendances |
| **PropTypes** | Validation des types de données passées via les props |
| **VS Code / IntelliJ** | Environnement de développement |
| **Navigateurs (Chrome / Edge)** | Pour tester l’application |

### 2.2 Structure du TP
<img width="367" height="607" alt="image" src="https://github.com/user-attachments/assets/59674464-1712-4be4-8c18-5421cc1b76ed" />


---

## 3. Résultat attendu

**Création du projet**
```
npx create-react-app tp-react
cd tp-react
npm start
```
<img width="516" height="260" alt="1" src="https://github.com/user-attachments/assets/c9fcaf0c-6ae5-4d05-8683-ec38b7556cba" />

Le serveur démarre à http://localhost:3000 et affiche la page d’accueil de React.
<img width="662" height="698" alt="2" src="https://github.com/user-attachments/assets/46158774-1ea8-4f01-95db-2097e65ee382" />

**Composant simple HelloWorld** ``` HelloWorld.js ```
<img width="514" height="150" alt="3" src="https://github.com/user-attachments/assets/a7028554-95d5-46a1-b2a9-b1639c5c230e" />

**Utilisation des props avec le composant Greeting** ```Greeting.js```

<img width="637" height="312" alt="4" src="https://github.com/user-attachments/assets/1708c0c3-fdb0-4de4-884d-2527acdad18d" />

**Composant Profil avec PropTypes** ```Profil.js```

_Installation de PropTypes_
```

npm install prop-types

```
<img width="680" height="279" alt="5" src="https://github.com/user-attachments/assets/d5740455-d4fd-4fcd-8a78-63ba5265b8fa" />

<img width="380" height="474" alt="6" src="https://github.com/user-attachments/assets/4f71e1ab-67c2-4bda-af16-431353a89b79" />

**Exercices pratiques**  ```Voiture.js``` et ```ListeCourses.js```

<img width="321" height="810" alt="7" src="https://github.com/user-attachments/assets/5f326248-5bca-442f-8b89-7d55cc6b178e" />
