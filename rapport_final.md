# Rapport d'audit de sécurité — Application Android DIVA

## Informations générales

| Champ | Valeur |
|---|---|
| **Application** | DIVA (Damn Insecure and Vulnerable App) |
| **Package** | jakhar.aseem.diva |
| **Version** | 1.0 |
| **SDK cible** | 23 (Android 6.0) |
| **Date d'audit** | 2025 |
| **Outil principal** | Drozer |
| **Environnement** | Android Emulator — Google sdk_gphone_x86 (Android 11) |

---

## Résumé exécutif

L'audit de l'application DIVA a révélé **5 vulnérabilités**, dont **3 de sévérité critique**. L'application expose des activités sensibles sans aucune protection, un content provider permettant la lecture et l'écriture non authentifiées, et présente des flags de configuration dangereux (`debuggable=true`, `allowBackup=true`). Une injection SQL a également été confirmée sur le content provider exposé.

L'application ne définit aucune permission personnalisée (`Defines Permissions: None`), ce qui signifie que tous ses composants exportés sont accessibles à n'importe quelle application installée sur le même appareil.

**Score de risque global : CRITIQUE**

---

## Méthodologie

1. **Analyse statique du manifeste Android** via `app.package.manifest`
2. **Cartographie des composants exposés** via Drozer (activities, services, receivers, providers)
3. **Vérification des protections** via intent-filters et flags d'export
4. **Test d'accessibilité des content providers** via scanner et requêtes directes
5. **Validation des injections SQL** via le paramètre `--selection`
6. **Analyse des risques** et mapping OWASP MASVS

---

## Découvertes principales

### V1 — Activities exportées sans protection (CRITIQUE)

Trois activités sont exportées sans aucune permission requise :

- `jakhar.aseem.diva.MainActivity`
- `jakhar.aseem.diva.APICredsActivity` — expose des credentials API
- `jakhar.aseem.diva.APICreds2Activity` — expose un second jeu de credentials API

N'importe quelle application peut lancer ces activités directement via un intent, contournant totalement le flux d'authentification normal.

---

### V2 — Content Provider non protégé + Injection SQL (CRITIQUE)

Le provider `jakhar.aseem.diva.NotesProvider` est exporté avec :
- `Read Permission: null`
- `Write Permission: null`

Les URIs suivantes sont accessibles sans authentification :
- `content://jakhar.aseem.diva.provider.notesprovider/notes`
- `content://jakhar.aseem.diva.provider.notesprovider/notes/`

Une injection SQL a été confirmée — les paramètres de sélection sont transmis directement à SQLite sans sanitisation. Les messages d'erreur exposent la structure interne des requêtes.

---

### V3 — Flag `debuggable=true` (CRITIQUE)

L'application est compilée avec le flag `debuggable=true`. Cela permet à n'importe quel utilisateur disposant d'un accès ADB d'attacher un débogueur au processus, d'inspecter la mémoire, d'extraire des clés de chiffrement et des tokens d'authentification en clair.

---

### V4 — Flag `allowBackup=true` (ÉLEVÉE)

Le flag `allowBackup=true` autorise l'extraction complète du répertoire de données de l'application via `adb backup`, sans nécessiter de privilèges root. Cela inclut les bases de données SQLite, les SharedPreferences et tous les fichiers internes.

---

### V5 — SDK cible obsolète (MOYENNE)

L'application cible `targetSdkVersion=23` (Android 6.0), publié en 2015. Ce niveau d'API est antérieur à de nombreuses améliorations de sécurité Android, notamment le modèle de permissions d'exécution renforcé et les protections des composants introduites dans les versions ultérieures.

---

## Recommandations prioritaires

### R1 — Désactiver l'export des activités internes
```xml
<!-- Avant -->
<activity android:name=".APICredsActivity" android:exported="true"/>

<!-- Après -->
<activity android:name=".APICredsActivity" android:exported="false"/>
```
Pour les activités devant rester accessibles, définir une permission de niveau `signature` :
```xml
<activity android:name=".APICredsActivity"
          android:exported="true"
          android:permission="jakhar.aseem.diva.permission.ACCESS_CREDS"/>
```

### R2 — Protéger le Content Provider
```xml
<provider android:name=".NotesProvider"
          android:authorities="jakhar.aseem.diva.provider.notesprovider"
          android:exported="false"
          android:readPermission="jakhar.aseem.diva.permission.READ_NOTES"
          android:writePermission="jakhar.aseem.diva.permission.WRITE_NOTES"/>
```
Implémenter également des requêtes paramétrées pour éliminer les injections SQL :
```java
// Utiliser des requêtes paramétrées
db.query("notes", projection, "id = ?", new String[]{id}, null, null, null);
```

### R3 — Désactiver les flags dangereux
```xml
<application
    android:debuggable="false"
    android:allowBackup="false">
```

### R4 — Mettre à jour le SDK cible
Cibler au minimum `targetSdkVersion=33` (Android 13) pour bénéficier des protections modernes, notamment l'obligation de déclarer explicitement `exported=true` pour les composants avec intent-filters.

### R5 — Définir des permissions personnalisées
```xml
<permission
    android:name="jakhar.aseem.diva.permission.ACCESS_CREDS"
    android:protectionLevel="signature"/>
```

---

## Annexes

### Annexe A — Tableau de triage complet
Voir fichier `triage.csv`

### Annexe B — Preuves collectées
Voir dossier `/preuves/` :
- `/preuves/activities/` — Activities exportées
- `/preuves/providers/` — Content providers exposés
- `/preuves/manifest/` — Analyse du manifeste

### Annexe C — Mapping OWASP MASVS
Voir fichier `checklist_fin.md`
