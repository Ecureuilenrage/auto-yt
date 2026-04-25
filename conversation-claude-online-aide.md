Je souhaite utiliser Claude Code comme pipeline de production de vidéos. J'imagine que je peux utiliser Claude Design. Et plein d'autres outils intégrés pour la génération et la création de vidéos pour faire une chaîne Youtube Faceless. Je souhaite que tu me poses toutes les questions nécessaires et que tu fasses toutes les recherches nécessaires pour venir me proposer cette pipeline.
13:37
Claude a répondu : Avant de partir en recherche tous azimuts, j'ai besoin de cadrer le projet — sinon je vais te proposer une pipeline générique qui ne servira pas.
Orchestrated strategic questions pour affiner pipeline vidéo YouTube

Avant de partir en recherche tous azimuts, j'ai besoin de cadrer le projet — sinon je vais te proposer une pipeline générique qui ne servira pas. Trois questions clés :

Réponds à ces 3 questions et je creuse ensuite : langue (FR/EN/les deux), voix (TTS type ElevenLabs ou ta propre voix), budget mensuel acceptable pour les API, et fréquence de publication cible. Une fois ces paramètres posés, je lance les recherches sur les outils CLI/API les plus pertinents (génération script, TTS, images/vidéo, montage automatisé via ffmpeg/Remotion, upload YouTube) et je te propose une pipeline orchestrée par Claude Code.
Vous avez dit : Q : Quel type de contenu vises-tu ?

Q : Quel type de contenu vises-tu ?
R : Autre — je préciserai

Q : Quel format principal ?
R : les 4

Q : Style visuel envisagé ? (plusieurs choix possibles)
R : Animation 2D / motion design, Je ne sais pas, à toi de recommander, Je sais que certaines personnes ont ce genre de pipeline. Et utilisent Claude Design ou alors des plugins pour faire tous les visuels.
13:41
Claude a répondu : OK, format multi-canal donc.
Identified missing niche details and prioritized clarification questions

OK, format multi-canal donc. Note rapide : « Claude Design » n'existe pas en tant que produit Anthropic — tu penses sans doute à Canva (que tu as connecté en MCP) ou à l'usage de Claude pour piloter des outils de design via API. On clarifiera ça dans la pipeline.

Il me manque la niche précise — décris-la en texte libre dans ta réponse (ex : « histoires de naufrages oubliés », « paradoxes mathématiques », « biographies de criminels français du XIXᵉ »…). Sans ça, impossible de calibrer la voix, le rythme, ou le style d'animation.

Et trois derniers paramètres :

Réponds à ces 3 questions + précise la niche, et je lance les recherches.
Vous avez dit : Q : Langue de la chaîne ?

Q : Langue de la chaîne ?
R : Anglais uniquement

Q : Approche voix ?
R : TTS IA uniquement (ElevenLabs, etc.)

Q : Budget mensuel pour les API/outils ?
R : Pas de limite si le ROI suit
13:43
Claude a répondu : Tu n'as pas précisé la niche, mais je peux déjà lancer la recherche sur l'architecture de la pipeline (qui reste majoritairement niche-agnostique) — on ajuster…
Orchestrating research priorities pour la pipeline vidéo

Tu n'as pas précisé la niche, mais je peux déjà lancer la recherche sur l'architecture de la pipeline (qui reste majoritairement niche-agnostique) — on ajustera les prompts spécifiques à la niche ensuite. Je creuse maintenant.
Architected comprehensive AI video pipeline with Remotion orchestration

Recherche terminée. Voici l'architecture proposée — et un constat important d'abord.

Réalité 2026 à intégrer dès maintenant

En juillet 2025, YouTube a expl
Virvid
icitement banni de la monétisation le contenu "non authentique" produit en masse par templates. L'IA reste autorisée comme accélérateur, mais sans direction créative humaine claire, le canal sera étouffé par l'algo. La niche est donc le levier #1, pas le tooling — j'y reviens à la fin.

L'architecture qui correspond exactement à ton intuition

« Claude Design » n'existe pas chez Anthropic, mais ce que tu décris existe — et c'est même mieux que ce que tu imaginais. Depuis janvier 2026, Remotion (framework de vidéo programmatique en React) a publié "Agent Skills", une couche conçue spécifiquement pour Claude Code : tu décris l'animation en langage naturel, Claude écrit le code React/TypeScript, Remotion render en MP4
Gaga AI
. Concrètement, des créateurs publient déjà des vidéos YouTube à 15k+ vues entièrement produites avec ce combo
Substack
. C'est littéralement du motion design 2D piloté par Claude — exactement ton brief.

Stack proposée (anglais, budget ROI)

    Orchestration — Claude Code (Opus 4.7) avec skills custom par étape de pipeline
    Idéation + script — Claude lui-même + web_search pour recherche de tendances
    Voix off — ElevenLabs Pro à 99 $/mois pour ~500 min de TTS qualité production
    BigVu
    , avec le modèle v3 qui supporte les balises émotionnelles
    Motion design 2D — Remotion + Agent Skills (cœur de la pipeline)
    B-roll IA générative (optionnel selon niche) — via fal.ai : Kling 3.0 à ~0,029 $/sec pour le volume, Veo 3.1 quand la qualité cinéma est nécessaire
    AI Free API
    Images fixes / thumbnails — FLUX ou Recraft via fal.ai, ou ton MCP Canva déjà connecté
    Musique — Suno API ou Udio pour le BGM
    Sous-titres — Whisper API → burn-in dans Remotion (auto-styling animé type capcut)
    Upload + SEO — Script Python avec YouTube Data API v3. Attention : videos.insert coûte 1600 unités, le quota par défaut est de 10 000/jour, soit ~6 uploads max par projet Cloud
    Postproxy

Workflow type d'une vidéo

Un dossier par vidéo. Claude Code enchaîne : script.md → storyboard.json (scènes + durées + visuels) → appel ElevenLabs → voiceover.mp3 → Whisper → subtitles.srt → composition Remotion qui consomme tout → final.mp4 → upload YouTube avec titre/description/tags générés. Tout en un seul npx claude orchestré.

Budget mensuel estimé (rythme de 5 vidéos/semaine)

ElevenLabs Pro 99 $ + API Claude ~50-150 $ + fal.ai B-roll 20-100 $ + Suno 10 $ ≈ 200-400 $/mois. Largement dans ton « pas de limite si le ROI suit ».

Ce qui me manque pour finaliser et coder la base

    La niche précise — tu n'as pas encore répondu. C'est le point bloquant. Sans elle, je ne peux pas calibrer le ton du script, le style visuel Remotion (corporate clean ? rétro ? cartoon ? data-viz ?), ni la voix ElevenLabs.
    Choix d'un format de départ — tu as coché les 4, mais en pratique on en valide un d'abord (je recommande Shorts pour itérer vite + retombées algo de cross-posting). Les autres formats viennent une fois le workflow stable.
    Machine de render — Mac ou PC, RAM/GPU ? Remotion render en local par défaut (sinon cloud via Remotion Lambda).
    Persona vocale — homme/femme, ton (narrateur calme, présentateur énergique, voix grave docu, etc.) ?

Réponds à ces 4 points et je te génère dans la foulée la structure complète du repo Claude Code (SKILL.md par étape, prompts, schémas JSON), prête à être clonée et lancée.
Vous avez dit : Concernant l'upload, je peux le faire moi tout seul.

Concernant l'upload, je peux le faire moi tout seul. Je n'ai pas forcément besoin d'utiliser l'upload SEO, mais c'est vrai qu'il faut que ce soit optimisé SEO pour que ça arrive dans les recherches, même en dehors de Google, de YouTube. 

Pour la niche Je serais tenté de dire :
- vulgarisation
- des listes de tops ou des faits insolites
- storytelling et des histoires

Il faut que ce soit le plus simple à rendre visuel, étant donné que je veux avoir le moins de travail possible et que je souhaite que cette pipeline puisse produire quasiment end-to-end une vidéo, du moins dans sa finale, si j'ai du travail à réaliser entre les pas. 

Après, pour le style visuel, c'est encore à déterminer. Il faut trouver son truc, donc je pense qu'on peut faire pas mal de tests pour que je trouve LA chose qui m'intéresse le plus. On ne sera pas limité à une seule chaîne. Si ça fonctionne, on pourra ouvrir 2, 3, 4, 5 chaînes.

Les voilà, eleven labs. Je les ai pas testés, mais 100 € par mois, c'est un peu cher pour le moment. Est-ce qu'il y a moyen de trouver quelque chose de moins cher? 

Pour le format de départ, j'ai coché les quatre, c'est vrai. Moi, je pense que les shorts, c'est trop compliqué, justement. Il faudrait qu'on aille sur d'autres types de vidéos.

Donc, soit format moyen, soit format long, 8 à 15 minutes. Et les shorts, ce sera après. Les shorts seulement en deuxième temps. 

On peut le faire en local. J'ai un PC qui devrait tenir la route. J'ai une RTX 5060 sur un PC portable et un processeur equivalent 

Ça dépendra de la niche. Pour le son, parce que pour le vocal, car ça dépend de ce qu'on présente : narrateur calme, énergique, voix grave de docus, si plus mystère, tu vois la nuance. 

Quand tu me dis que tu génères, dans la foulée, une structure complète du repo Claude Code, c'est-à-dire des skills par étapes, donc un skill par chose, ou alors tu peux aussi trouver en ligne, recherche en ligne, des repos et des skills avant de me répondre pour ça.

Ensuite, les prompts et les schémas JSON, ça, c'est cool, mais fais des recherches maximales sur ce genre de production pipeline. Ça existe, il y en a plein. J'arrive juste pas à mettre le doigt dessus.
13:51
Claude a répondu : OK je note tout, je creuse les deux points clés (alternatives TTS + repos existants) avant de te répondre.
Compilant des alternatives économiques à ElevenLabs pour narration

OK je note tout, je creuse les deux points clés (alternatives TTS + repos existants) avant de te répondre.
Synthétisé repos existants, alternatives TTS économiques, architecture pipeline vidéo

Recherche bouclée. Trois grosses nouvelles, dont une qui change la donne sur le budget.

Sur la voix : tu n'as pas besoin d'ElevenLabs

Avec ta RTX 5060, tu peux faire tourner du TTS open-source de qualité ElevenLabs gratuitement en local. Deux candidats sérieux :

    Kokoro (Apache 2.0, 82M paramètres) — tourne à 96× temps réel sur GPU basique, gratuit pour usage commercial
    Inworld
    . Idéal pour vulgarisation et tops/faits — narration claire, stable. Pas de voice cloning. Sur RTX 4090, génère 100 mots en 3s
    ReviewNexa
    ; ta 5060 sera évidemment plus lente mais largement viable.
    Chatterbox (MIT, par Resemble AI) — a battu ElevenLabs dans des blind tests à 63,8 % de préférence, et clone une voix à partir de 5-10 secondes de référence
    Nerdynav
    . Parfait pour le storytelling où tu veux une voix mystère/grave/docu identifiable.

Si tu veux du cloud sans te prendre la tête : OpenAI gpt-4o-mini-tts à ~0,015 $/min, ou Fish Audio S2 à ~15 $/1M caractères (≈12× moins cher qu'ElevenLabs à qualité comparable). Pour démarrer, je recommande Kokoro local pour 90 % des vidéos + Chatterbox local quand tu veux une voix clonée signature. Coût TTS : 0 $.

Sur les repos existants : oui, ça pullule

Ton intuition est juste, voici les références qui comptent :

    MoneyPrinterTurbo (50 300 ⭐, harry0703) — web UI, AI script + stock footage + TTS + sous-titres + BGM, supporte 16:9 et 9:16
    Aiforautomation
    . La référence du domaine.
    MoneyPrinterV2 (15 700 ⭐) — version CLI, passée en mars 2026 sur Ollama + KittenTTS pour tourner 100 % local et gratuit
    Aiforautomation
    .
    MoneyPrinterTurbo-Extended (Asad-Ismail) — fork qui ajoute Chatterbox TTS local, surlignage mot-à-mot des sous-titres, et recherche sémantique des clips vidéo au lieu d'une sélection aléatoire
    GitHub
    . Le plus intéressant techniquement.
    SmartClipAI/faceless-video-generator — supporte des types d'histoires (Scary, Mystery, Bedtime, History, Urban Legends, Motivational, Fun Facts, Philosophy)
    GitHub
    — colle parfaitement à tes 3 niches candidates, à étudier en priorité.
    YumCut (Next.js, local-first), VUZA (Pinterest scraper + Pexels + Pixabay, $0), Viral-Faceless-Shorts-Generator (Coqui TTS + FFmpeg + alignement Aeneas).

Aucun n'est natif Claude Code. Aucun ne fait du long format 8-15 min de manière vraiment polie — la majorité vise Shorts. C'est exactement la zone de différenciation où ta pipeline peut être meilleure.

Architecture révisée

Vu ton hardware, ton budget, et le fait que tu veux tester plusieurs niches → stack 100 % local au démarrage, cloud seulement pour les briques qui ne tournent pas chez toi :

    Orchestrateur — Claude Code (Opus 4.7), avec un repo faceless-pipeline/ versionné Git
    Script + storyboard JSON — Claude lui-même
    Voix — Kokoro (défaut) + Chatterbox (storytelling) en local
    Visuels — selon niche : stock (Pexels/Pixabay APIs gratuites) + AI images (FLUX local sur ta 5060, ou Recraft via fal.ai), Ken Burns + parallax
    Motion graphics 2D — Remotion + Agent Skills pour intros/transitions/data viz (le Kurzgesagt-light)
    Sous-titres — Whisper local (faster-whisper) → burn-in via FFmpeg ou Remotion
    B-roll IA générative (option premium) — Veo 3.1 Lite à 0,05 $/sec sur fal.ai pour les plans rares qui en valent la peine
    Musique — bibliothèque libre (YouTube Audio Library) ou Suno API si tu veux du custom
    Composition finale — FFmpeg orchestré par Claude Code (rapide, prouvé) OU Remotion (plus joli, plus lent)
    SEO — Claude génère titre/description/tags optimisés, tu fais l'upload manuel toi-même

Coût mensuel réel : 5-30 $ (juste l'API Claude pour les scripts + éventuellement fal.ai au cas par cas). Énorme écart avec mon estimation initiale.

Plan d'action concret

Plutôt que de tout réinventer, je propose la séquence :

    Je clone MoneyPrinterTurbo-Extended sur ton PC + on l'étudie ensemble pour comprendre la mécanique (FFmpeg, Whisper, Chatterbox, semantic clip matching) — 1 soirée
    Je conçois ton repo faceless-pipeline/ orchestré par Claude Code, avec un SKILL.md par étape (/script-generator, /storyboard, /tts-narration, /visual-fetcher, /subtitle-burner, /composer, /seo-pack), des schémas JSON typés entre étapes, et un CLAUDE.md global qui documente le flow
    Tu lances claude dans le repo, tu dis « nouvelle vidéo : sujet X, niche Y, durée 10 min, voix mystère » → Claude orchestre les skills dans l'ordre
    On valide sur une niche test (parmi tes 3) avant de cloner la pipeline pour les autres chaînes

Question qui reste vraiment bloquante

Tu m'as donné 3 candidats de niche en disant « le plus simple à rendre visuel ». Réponse honnête : sur ces 3, les tops/faits insolites sont de loin le plus simple — la structure « 1 fait = 1 image + 1 phrase » est trivialement automatisable, et c'est l'ancrage le plus court à valider l'algo. Le storytelling demande des images cohérentes entre scènes (plus dur, plus cher). La vulgarisation demande des animations (Remotion, plus de travail).

Recommandation : on commence par tops/faits insolites en anglais, format 8-12 min, voix Kokoro narrateur calme. Une fois la pipeline rodée, on duplique et on adapte pour storytelling et vulgarisation sur les chaînes 2 et 3. OK pour démarrer là-dessus ? Si oui, je passe à l'étape 2 et je génère la structure de repo complète.