> Morceau de la version Markdown de **Bien démarrer avec Claude Code**, version 3.11.1 : « 15. Déléguer », partie 2 sur 3.
>
> - Précédent : [15. Déléguer (partie 1 sur 3)](https://gmag-dev.github.io/bien-demarrer-claude-code/md/15-deleguer-1.md)
> - Suivant : [15. Déléguer (partie 3 sur 3)](https://gmag-dev.github.io/bien-demarrer-claude-code/md/15-deleguer-3.md)
> - Sommaire : [llms.txt](https://gmag-dev.github.io/bien-demarrer-claude-code/llms.txt), tous les morceaux dans l'ordre de lecture
> - Page en ligne : <https://gmag-dev.github.io/bien-demarrer-claude-code/15-deleguer.html#h-s15-5>
> - Licence du texte : <https://creativecommons.org/licenses/by-nc-nd/4.0/>

---

### 15.5 Une session sans personne : `claude -p` en script et en CI

Nouveau · 18 nov. 2026 Une relecture à chaque demande de fusion, un contrôle chaque nuit, le même travail sur cent fichiers : personne n’est là pour répondre à une demande de permission, et une session qui attend une réponse attend pour rien. Le [mode non interactif](https://gmag-dev.github.io/bien-demarrer-claude-code/annexe-b-glossaire.html#g-mode-non-interactif) fait ce travail sans personne : `-p`, ou `--print`, lance n’importe quelle commande `claude` sans interface, et la réponse sort sur la sortie standard [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). La règle tient en une phrase : décidez d’avance, dans la commande, tout ce que la session peut faire. Sans `--bare`, des fichiers du dépôt en décident aussi, et même avec lui, ses réglages comptent encore (ci-dessous).

**Ce qu’elle peut faire.** Depuis la version 2.1.302, une session `claude -p` démarre en mode Manual quand rien ne fixe le mode, et un appel qui demanderait votre accord y est refusé, sauf si un hook `PermissionRequest` ou un outil passé par `--permission-prompt-tool` l’approuve [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). Quatre drapeaux disent le reste [\[115\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-cli-reference) :

- `--tools` restreint les outils intégrés que Claude peut employer, en liste blanche : `--tools "Read,Grep,Glob"` ne laisse que la lecture,
- `--allowedTools` laisse passer sans demande les appels qu’il nomme, dans la syntaxe des règles de permission. La documentation écrit `Bash(git diff *)`, avec une espace avant le joker : sans elle, `Bash(git diff*)` attraperait aussi `git diff-index` [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless),
- `--permission-mode dontAsk` refuse tout appel qui aurait demandé un accord, ce que la documentation juge utile pour une intégration continue verrouillée, et `--permission-prompts none` se passe quand personne ne peut répondre : un appel qui attendrait une réponse est alors refusé [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless) [\[115\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-cli-reference).

**Ce qu’elle charge.** Sans `--bare`, une session `claude -p` exécute les hooks du `.claude/settings.json` du dossier et connecte les serveurs de son `.mcp.json`, même dans un dossier jamais approuvé : elle n’affiche ni boîte de confiance ni demande par serveur [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). `--bare` saute la découverte des hooks, skills, commandes, sous-agents, plugins, serveurs MCP, de la mémoire automatique et de `CLAUDE.md`, et la documentation le recommande pour les scripts et l’intégration continue, où il donne le même résultat sur chaque machine [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless) [\[115\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-cli-reference). `--bare` lit pourtant encore les fichiers de réglages et leurs règles de permission [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). Le bloc `env` des réglages du projet s’applique toujours, de même que des commandes d’aide comme `awsAuthRefresh`. Dans un dépôt que vous n’avez pas inspecté, la documentation propose d’abord `--setting-sources user`, qui ne lit ni les réglages du projet ni son `.mcp.json` [\[14\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-permissions). Exception : les skills du dossier `.claude/skills/` d’un dossier passé par `--add-dir` se chargent, mais pas ses commandes ni ses agents. La session n’en reçoit pourtant pas la liste : nommez dans le prompt le skill à employer [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). En mode `--bare`, Claude Code ne lit jamais la connexion d’un abonnement ni le trousseau du système : sur l’API d’Anthropic, il lui faut `ANTHROPIC_API_KEY` dans l’environnement, ou un `apiKeyHelper` dans le JSON passé par `--settings` [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless).

**Ce qu’elle rend.** `--output-format` vaut `text`, le défaut, `json`, qui donne le résultat, l’identifiant de session et des métadonnées, ou `stream-json`, un objet JSON par ligne [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). Avec `--json-schema`, la réponse porte une sortie structurée dans le champ `structured_output`, absent si la session n’a pas pu la produire, par exemple après un refus : vérifiez sa présence avant de vous en servir [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). Le code de sortie vaut 0 en cas de succès et autre chose en cas d’échec, et un arrêt par SIGTERM sort en 143 [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). Un serveur MCP ou un plugin qui n’a pas démarré ne change pas ce code : la fiche ci-dessous dit comment le voir. Dans l’exemple qui suit, `set -euo pipefail` arrête le script si `claude` échoue, et `jq -e` l’arrête si la réponse n’a pas d’identifiant de session. La seconde demande reprend la session par cet identifiant, et retrouve donc la liste de la première :

```bash
set -euo pipefail
session_id=$(claude -p "Liste chaque date de brouillons/PASS-B-031.md" --permission-mode dontAsk \
  --tools "Read,Grep,Glob" --allowedTools "Read,Grep,Glob" --output-format json | jq -er '.session_id')
claude -p "Pour chaque date listée, cite sa ligne dans courriers/PASS-C-031.txt" --permission-mode dontAsk \
  --tools "Read,Grep,Glob" --allowedTools "Read,Grep,Glob" --resume "$session_id"
```

`--fork-session` reprend sous un nouvel identifiant, `--session-id` impose votre propre identifiant, un UUID, et `--no-session-persistence`, en mode `-p` seulement, n’enregistre pas la session sur le disque : elle ne pourra pas être reprise [\[115\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-cli-reference).

**Ses bornes, et ce qu’elles valent.** `--max-turns` borne les tours, sans limite par défaut [\[115\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-cli-reference). `--max-budget-usd` arrête la session quand la dépense estimée atteint son montant, mais l’estimation se fait côté client, peut différer de la facture, et la dépense peut dépasser le plafond : gardez de la marge [\[115\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-cli-reference). Son tour fini, une session `claude -p` peut rester ouverte pour attendre le travail d’arrière-plan que Claude a lancé. Tant qu’une commande d’arrière-plan lancée par la conversation principale tourne, elle l’attend. Sinon, après dix minutes d’attente sans activité, elle arrête ce qui tourne encore et en perd le résultat partiel. `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` change ce plafond de dix minutes, et à `0` la session attend sans plafond [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). L’entrée standard est plafonnée à 10 Mo : au-delà, écrivez le contenu dans un fichier et donnez son chemin [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless).

**En intégration continue.** Sur GitHub, l’action `anthropics/claude-code-action@v1` fait tourner Claude Code dans un workflow. `/install-github-app`, lancé depuis Claude Code, installe l’application GitHub, ajoute le secret et prépare le workflow, sur un dépôt de github.com dont vous êtes administratrice [\[116\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-github-actions). L’action a deux modes : sans entrée `prompt`, elle attend la mention `@claude` dans un ticket ou une demande de fusion. Avec une entrée `prompt`, elle tourne sans mention [\[116\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-github-actions). Elle s’authentifie par une clé d’API, `ANTHROPIC_API_KEY`, par un jeton d’abonnement Pro, Max, Ultra, Team ou Enterprise, `CLAUDE_CODE_OAUTH_TOKEN`, que crée `claude setup-token` sur votre poste, ou par une fédération d’identité OIDC, sans secret statique dans le dépôt [\[116\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-github-actions). Un job qui lance `claude -p --bare` ne lit aucune connexion d’abonnement : sur l’API d’Anthropic, il lui faut une clé d’API, ou un `apiKeyHelper` [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless). Chaque exécution consomme des minutes de GitHub Actions et des jetons du modèle [\[116\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-github-actions). Sur GitLab, l’intégration est en bêta et maintenue par GitLab : un job lance `claude -p` [\[117\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-gitlab-ci-cd).

> **⚠️ Attention**
>
> Une intégration continue qui fait lire à Claude un ticket ou une demande de fusion réunit souvent la triade létale : les secrets du job, un contenu écrit par n’importe qui, et le droit de pousser ou de commenter ([section 10.3](https://gmag-dev.github.io/bien-demarrer-claude-code/10-securite.html#s10-3)). Un contributeur externe peut y cacher une instruction dans un commentaire HTML, un caractère invisible ou un attribut caché. L’action en retire une partie, mais de nouvelles techniques peuvent passer : relisez le contenu brut d’un contributeur externe avant de le faire traiter [\[81\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-claude-code-action-security). Les déclencheurs `pull_request_target` et `workflow_run` tournent avec les secrets du dépôt de base : ne récupérez pas (`checkout`) le code d’une demande de fusion non fiable à la racine de l’espace de travail avant l’action. Si l’action accepte des personnes sans accès en écriture (`allowed_non_write_users`), n’employez pas de jeton d’accès personnel de GitHub, statique, qu’une injection pourrait faire sortir peu à peu. Laissez `show_full_output` coupé, comme il l’est par défaut : sur un dépôt public, ces journaux sont publics [\[81\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-claude-code-action-security). La documentation conseille de ne pas envoyer directement à Claude un contenu non fiable par un tube (`|`) [\[21\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-security), et de relire ses changements avant la fusion [\[116\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-github-actions). Enfin, le workflow n’est une dernière porte que si sa définition est protégée, par une revue obligatoire de ses fichiers et la protection de la branche ([section 11.2](https://gmag-dev.github.io/bien-demarrer-claude-code/11-commits-et-collaboration.html#s11-2)).

Chez Passerelle, Bernard ne branche pas Claude sur les demandes de fusion : le dépôt reçoit des contributions de bénévoles, et rien ne doit sortir sans Odile. Il garde `claude -p` pour la boucle du lot, sur sa copie inspectée, avec les seuls outils de lecture, gardés par `--tools` et approuvés d’avance, et sans outil MCP, comme dans l’exercice de passage en fin de chapitre : les outils intégrés de la session ne peuvent ni écrire ni lancer de commande.

> **🎓 Fonctions avancées et bonnes pratiques : le mode non interactif et l’Agent SDK**
>
> - **Le mode `--bare`.** Il ne lance aucun hook et ne découvre ni commandes, ni sous-agents, ni plugins, ni serveurs MCP, ni mémoire automatique, ni `CLAUDE.md`, et des skills seulement ceux d’un dossier passé par `--add-dir`, sans en donner la liste à Claude. On passe ce qu’il faut par drapeau, comme `--settings` ou `--mcp-config` [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless).
> - **Les sorties.** `--output-format` vaut `text`, `json` ou `stream-json`, et `--json-schema` rend une sortie structurée dans `structured_output`, dont on vérifie la présence avant de s’en servir [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless).
> - **Les portes d’intégration continue.** Un tableau `plugin_errors` ou `mcp_server_errors` non vide dans l’événement `system/init` doit faire échouer la chaîne, puisque le lancement, lui, sort proprement [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless).
> - **Le SDK.** Il offre les mêmes outils, la même boucle et la même gestion du contexte, avec des hooks en fonctions, des sous-agents, MCP et les permissions [\[118\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-sdk-overview).
> - **Le piège.** Sans `--bare`, `claude -p` exécute les hooks du `.claude/settings.json` d’un dossier jamais approuvé, sans dialogue [\[64\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-headless).
>
> Toutes les fonctions avancées, les bonnes pratiques et les pièges : [annexe L](https://gmag-dev.github.io/bien-demarrer-claude-code/annexe-l-fiches-des-composants.html#ann-l), [section L.16](https://gmag-dev.github.io/bien-demarrer-claude-code/annexe-l-fiches-des-composants.html#s-l-16).

### 15.6 Quand ne pas paralléliser

Ce guide propose un test en quatre questions. On parallélise seulement si les quatre réponses sont « oui » :

1. Les sous-tâches écrivent-elles dans des fichiers disjoints ? La lecture partagée est permise.
2. Chacune peut-elle démarrer sans le résultat d’une autre ?
3. Chacune a-t-elle son propre critère de fin, vérifiable ?
4. Le budget de la journée le permet-il ([chapitre 9](https://gmag-dev.github.io/bien-demarrer-claude-code/9-usage-et-cout-sans-credits-d-usage.html#ch9)) ?

Le parallélisme a un coût. Dans les données d’Anthropic sur son système de recherche, publiées en juin 2025, un agent consomme environ 4 fois les jetons d’un simple échange sans outils, et un système multi-agents environ 15 fois. Sur l’évaluation BrowseComp, l’usage de jetons explique à lui seul 80 % de la variance de performance [\[103\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-multi-agent-research-system). Ces ordres de grandeur valent pour ce système, pas pour une session de Claude Code.

Certaines tâches s’y prêtent mal :

- celles où tous les agents doivent partager le même contexte, ou qui ont de fortes dépendances entre agents. La plupart des tâches de code offrent moins de parallélisme réel que la recherche [\[103\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-multi-agent-research-system),
- les tâches séquentielles, les modifications d’un même fichier et le travail très dépendant, pour lesquels une seule session ou des sous-agents valent mieux qu’une équipe [\[111\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-teams),
- les allers-retours fréquents, un petit changement ciblé, ou une tâche où la latence compte : restez alors dans la session principale [\[44\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-sub-agents).

*Dessin : Paralléliser ou non, le test en quatre questions. Schéma : la description suit.*

**Figure 15.1 :** Paralléliser ou non, le test en quatre questions. En bleu les questions, en vert la voie du parallélisme, en rouge l’arrêt : un seul « non » suffit pour rester en une session. Test proposé par ce guide, d’après [\[103\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-multi-agent-research-system), [\[111\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-teams) et [\[44\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-sub-agents).

Le même test, en texte :

1. Les sous-tâches écrivent-elles dans des fichiers disjoints ? Si non, restez en une session.
2. Chacune démarre-t-elle sans le résultat d’une autre ? Si non, restez en une session.
3. Chacune a-t-elle son critère de fin ? Si non, restez en une session.
4. Le budget du jour le permet-il ? Si oui aux quatre, parallélisez, un brief par part.

Chez Passerelle, la vérification des dates passe le test : chaque lot de courriers est disjoint, et le rapport revient dans la réponse. La mise à jour du lexique ne le passe pas : tous les brouillons en dépendent, et il n’a qu’un écrivain. Elle reste dans la session de Bernard.

> **💡 Conseil**
>
> Dans le doute, restez en une session. Paralléliser coûte plus de jetons et ne fait gagner du temps que si les morceaux sont vraiment indépendants. Un seul « non » au test suffit pour renoncer.

### 15.7 Les équipes d’agents, une fonction expérimentale

Vous n’avez pas besoin des équipes d’agents pour bien déléguer : les sous-agents des sections précédentes suffisent dans la plupart des cas. Claude Code propose pourtant des équipes d’agents, une fonction expérimentale et désactivée par défaut, qui s’active par la variable d’environnement `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Une équipe se compose d’un chef d’équipe fixe et de coéquipiers qui ont chacun leur propre contexte. Ils partagent une liste de tâches, dont la prise utilise un verrou de fichier, et chaque agent a sa boîte aux lettres [\[111\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-teams).

Les limites actuelles sont nettes : une équipe par session, pas d’équipes imbriquées, pas de reprise des coéquipiers qui tournent dans le même processus. Un coéquipier ne peut ni approuver une permission, ni passer à un autre une action refusée pour qu’elle passe quand même. Le coût croît avec le nombre de coéquipiers, et la documentation suggère trois à cinq coéquipiers, et cinq à six tâches par coéquipier [\[111\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-teams).

**Tableau 15.6 :** Sous-agents et équipe d’agents, d’après [\[44\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-sub-agents) et [\[111\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-teams).

| Critère | Sous-agents | Équipe d’agents |
| --- | --- | --- |
| Statut | fonction standard | expérimentale, désactivée par défaut |
| Contexte | neuf et isolé, seul un résumé revient | propre à chaque coéquipier |
| Coordination | par la session principale | liste de tâches partagée, boîtes aux lettres |
| Permissions | remontent dans la session principale | un coéquipier n’en approuve aucune |
| Mauvais cas | allers-retours fréquents, petit changement ciblé | tâches séquentielles, même fichier, travail très dépendant |

Les équipes d’agents changent vite : avant de vous en servir, relisez leur page de documentation et le journal des versions de votre version de Claude Code [\[111\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-agent-teams) [\[1\]](https://gmag-dev.github.io/bien-demarrer-claude-code/sources.html#src-changelog).
