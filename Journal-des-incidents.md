cat << 'EOF' > Journal-des-incidents.md
# Journal des incidents

Ce journal retrace les incidents rencontrés sur le projet : constat, commandes utilisées et correction.

## Incident #1 — Clonage avec variable d'organisation non définie

* **Constat :** `git clone "https://github.com/$ORG/gestion-notes.git"` a échoué (`Repository not found`) car `$ORG` n'était pas renseignée dans la session Git Bash.
* **Commandes utilisées :**
  ```bash
  rm -rf gestion-notes
  git clone [https://github.com/keyce-b3-gestion-notes/gestion-notes.git](https://github.com/keyce-b3-gestion-notes/gestion-notes.git)