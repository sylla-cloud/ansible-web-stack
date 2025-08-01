

markdown
# 🚀 Ansible Web Stack Project

Ce projet automatise le déploiement sécurisé d'une **stack web** sur un ou plusieurs serveurs Linux. Il s'appuie sur **Ansible**, une solution puissante d’automatisation, pour assurer la configuration système, la sécurité réseau, et une supervision basique.

---

## 📌 Objectifs

- Installer et configurer **Apache** + **PHP**
- Créer des **utilisateurs administrateurs**
- Ouvrir les **ports du pare-feu** nécessaires (SSH, HTTP, HTTPS)
- Déployer un script de **monitoring** pour surveiller l’espace disque
- Organiser l’automatisation avec des **rôles Ansible modulaires**

---

## 🏗️ Structure du projet

bash
ansible-web-project/
├── inventory/
│   └── hosts.ini
├── group_vars/
│   └── all.yml
├── roles/
│   ├── apache/
│   ├── firewall/
│   ├── monitoring/
│   └── users/
├── site.yml
├── ansible.cfg
└── README.md


---

*🔧 Rôles inclus*
RôleDescription`users`Crée les comptes utilisateurs et groupes sudo`firewall`Configure et sécurise les ports via `firewalld``apache`Installe et configure Apache + PHP`monitoring`Déploie un script de surveillance via cron---

*⚙️ Variables*

Définies dans `group_vars/all.yml`:

yaml
web_packages:
  - httpd
  - php
firewall_ports:
  - 22
  - 80
  - 443
users:
  - name: webadmin
    groups: wheel
monitoring_script: check_disk.sh


---

*🚀 Exécution*

Lancer le déploiement:

bash
ansible-playbook site.yml --ask-become-pass


Ou par rôle spécifique:

bash
ansible-playbook site.yml --tags apache


---

*🔐 Sécurité*

Les données sensibles (mots de passe, clés API) peuvent être chiffrées avec *Ansible Vault*:

bash
ansible-vault create secrets.yml


Puis ajoutées au playbook avec:

yaml
vars_files:
  - secrets.yml
```

---

✅ Test et validation

- Testé avec --check pour les simulations
- Vérification de l'idempotence: plusieurs exécutions → aucun changement inutile
- Gestion des erreurs et des blocs conditionnels ajoutée pour robustesse

---

👨‍💻 Auteur

Projet développé dans le cadre d’un entraînement à la certification RHCE / démonstration de compétences en administration Linux et automatisation via Ansible.

---
