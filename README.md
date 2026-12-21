# kenyans-games-gitops
Kubernetes manifests (Argo CD app `kenyans-games`) for a fresh Drupal 11 site
running the five Boxraft "Kenyans" game modules at https://games.app.boxraft.com.
Image `ghcr.io/boxraft/kenyans-games` (built from boxraft/kenyans_custom_modules_games).
MariaDB + Drupal with persistent volumes; auto-installs and enables the modules on first boot.
