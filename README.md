<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Run, Children - Lore Database</title>
    <!-- Palette: Dark Gray / Red Accent (to match the intense, dark vibe) -->
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Font: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
            /* Changement: Background du corps en dégradé Noir à Rouge Foncé */
            background: linear-gradient(135deg, #000000 0%, #300000 70%, #8B0000 100%);
            background-attachment: fixed; /* Pour que le dégradé reste fixe au scroll */
        }
        
        .nav-link {
            @apply block w-full text-left py-3 px-4 rounded-lg text-gray-300 hover:bg-gray-700 hover:text-white transition-colors duration-200;
        }
        
        /* Red accent color */
        .nav-link.active {
            @apply bg-red-600 text-white font-semibold shadow-md;
        }
        
        .page-content {
            @apply max-w-7xl mx-auto p-4 md:p-8;
        }
        
        .tab-button {
            @apply py-2 px-5 text-lg font-medium text-gray-400 rounded-t-lg hover:text-white hover:bg-gray-700 transition-colors duration-200;
        }
        
        .tab-button.active {
            @apply text-white bg-gray-700 border-b-2 border-red-400;
        }
        
        .character-card {
            @apply bg-gray-800 rounded-lg shadow-lg overflow-hidden transition-all duration-300 transform hover:scale-105 hover:shadow-red-500/30 cursor-pointer;
        }
        
        .modal-backdrop {
            @apply fixed inset-0 bg-black/80 flex items-center justify-center z-50 p-4 transition-opacity duration-300;
        }
        
        .modal-content {
            @apply bg-gray-800 text-gray-100 rounded-lg shadow-2xl w-full max-w-4xl max-h-[90vh] overflow-y-auto;
        }

        /* Custom Scrollbar for Modal */
        .modal-content::-webkit-scrollbar {
            width: 8px;
        }
        .modal-content::-webkit-scrollbar-track {
            background: #2d3748; /* gray-700 */
        }
        .modal-content::-webkit-scrollbar-thumb {
            background: #dc2626; /* red-600 */
            border-radius: 4px;
        }
        .modal-content::-webkit-scrollbar-thumb:hover {
            background: #ef4444; /* red-500 */
        }

        /* Custom table styles for dark mode */
        th {
            @apply bg-gray-700 p-3 text-left text-sm font-semibold uppercase tracking-wider text-red-300;
        }
        td {
            @apply p-3 border-b border-gray-700;
        }
        tr:last-child td {
            @apply border-b-0;
        }
        tr:hover {
            @apply bg-gray-700/50;
        }
        
        /* Fun Fact Card - Click to Reveal */
        .fun-fact-card {
            @apply bg-gray-800 p-5 rounded-xl shadow-lg border-l-4 border-red-500 cursor-pointer transition-all duration-300;
        }
        .fun-fact-card:hover {
            @apply bg-gray-700/80 shadow-red-500/40;
        }
        .fun-fact-card .content {
            transition: max-height 0.4s ease-out, opacity 0.4s ease-out;
        }
        .fun-fact-card.collapsed .content {
            max-height: 0;
            opacity: 0;
            overflow: hidden;
        }
        .fun-fact-card.expanded .content {
            max-height: 500px; /* Large enough to show content */
            opacity: 1;
        }
        .reveal-prompt {
            @apply text-red-400 text-sm font-semibold mt-2;
        }
    </style>
</head>
<body class="text-gray-100 flex min-h-screen">

    <!-- Sidebar Navigation -->
    <aside class="w-64 bg-gray-800 shadow-2xl flex-shrink-0 hidden md:block">
        <div class="p-6">
            <h1 class="text-3xl font-bold text-white tracking-tighter">RUN, <span class="text-red-400">CHILDREN</span></h1>
            <p class="text-xs text-gray-400 -mt-1">Lore Database</p>
        </div>
        <nav class="mt-4 px-4">
            <button data-page="home" class="nav-link active">Home</button>
            <button data-page="characters" class="nav-link">Characters</button>
            <button data-page="locations" class="nav-link">Locations & World</button>
            <button data-page="objects" class="nav-link">Key Objects</button>
            <button data-page="ships" class="nav-link">Ships (Relationships)</button>
            <button data-page="summaries" class="nav-link">Season Summaries</button>
            <button data-page="funfacts" class="nav-link">Headcanons & Fun Facts</button>
        </nav>
    </aside>

    <!-- Main Content Area -->
    <main id="content-area" class="flex-1 overflow-y-auto">
        
        <!-- Home Page -->
        <div id="page-home" class="page-content">
            <h2 class="text-4xl font-extrabold text-white mb-6">Welcome to the Run, Children Lore Database</h2>
            <div class="bg-gray-800 p-6 rounded-lg shadow-xl">
                <h3 class="text-2xl font-semibold text-red-300 mb-3">Core Pitch</h3>
                <p class="text-gray-300 leading-relaxed mb-4">
                    *Run, Children* is a dark psychological thriller centered around the detached, nihilistic scientist <strong>Akira Star</strong>. Obsessed with achieving unstable immortality via a potent drug called <strong>Ketamine</strong>, Akira uses human test subjects (the "Subjects") to explore human nature and emotion.
                </p>
                <p class="text-gray-300 leading-relaxed mb-4">
                    The narrative unfolds in two main seasons: <strong>Season 1 (2014)</strong> details the horrors within the isolated <strong>Star Lab</strong> in Kobe, Japan. <strong>Season 2 (2015)</strong> follows the aftermath, where the Ketamine outbreak turns Japan into a frozen, apocalyptic landscape filled with 'immortal corpses'—victims who cannot truly die.
                </p>
                <p class="text-gray-300 leading-relaxed">
                    The heart of the story rests on the fractured relationship between <strong>Volkov Palszaack</strong> (Experiment 001) and <strong>Yukino Saïoto</strong> (Experiment 006), whose bond represents the only stable emotional anchor in a world consumed by chaos and cold obsession.
                </p>
                
                <div class="mt-8 grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <h4 class="text-xl font-semibold text-red-300 mb-2">Key Atmosphere</h4>
                        <ul class="list-disc list-inside text-gray-300 space-y-1">
                            <li><strong>Music Vibe:</strong> "Sex, Drugs, Etc." (Jet) – defining the core mood.</li>
                            <li><strong>Lab Inspiration:</strong> *Alien Stage* – focusing on isolated lab abuse.</li>
                        </ul>
                    </div>
                    <div>
                        <h4 class="text-xl font-semibold text-red-300 mb-2">Central Themes</h4>
                        <ul class="list-disc list-inside text-gray-300 space-y-1">
                            <li>Emotional Detachment vs. Destructive Attachment.</li>
                            <li>The Cost of Unstable Immortality.</li>
                            <li>Survival and Resilience Against Abuse.</li>
                            <li>Post-Apocalyptic Chaos and Sanity.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Characters Page -->
        <div id="page-characters" class="page-content hidden">
            <h2 class="text-4xl font-extrabold text-white mb-6">Characters – Who's Who in the Chaos?</h2>
            
            <!-- Character Tabs -->
            <div class="border-b border-gray-700 mb-6">
                <nav class="-mb-px flex space-x-6">
                    <button class="tab-button active" data-tab="s1">Season 1 (2014) - The Lab</button>
                    <button class="tab-button" data-tab="s2">Season 2 (2015) - The Apocalypse</button>
                </nav>
            </div>
            
            <!-- Season 1 Content -->
            <div id="tab-content-s1" class="tab-content">
                <h3 class="text-3xl font-bold text-red-300 mb-5">Main Subjects (The Core Drama)</h3>
                <div id="s1-main-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Character cards will be dynamically inserted here by JS -->
                </div>
                
                <h3 class="text-3xl font-bold text-red-300 mt-12 mb-5">Personnel & Connections</h3>
                <div id="s1-personnel-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Character cards will be dynamically inserted here by JS -->
                </div>
            </div>
            
            <!-- Season 2 Content -->
            <div id="tab-content-s2" class="tab-content hidden">
                <h3 class="text-3xl font-bold text-red-300 mb-5">The Core Team (The Survivors)</h3>
                <div id="s2-core-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Character cards will be dynamically inserted here by JS -->
                </div>
                
                <h3 class="text-3xl font-bold text-red-300 mt-12 mb-5">Others and Antagonists</h3>
                <div id="s2-antag-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Character cards will be dynamically inserted here by JS -->
                </div>
            </div>
        </div>
        
        <!-- Locations Page -->
        <div id="page-locations" class="page-content hidden">
            <h2 class="text-4xl font-extrabold text-white mb-6">Locations – Where the Drama Unfolds</h2>
            <div class="bg-gray-800 rounded-lg shadow-xl overflow-hidden">
                <table class="w-full">
                    <thead>
                        <tr>
                            <th>Location</th>
                            <th>Description</th>
                            <th>Role in the Lore</th>
                        </tr>
                    </thead>
                    <tbody id="locations-table-body">
                        <!-- Location rows will be dynamically inserted here by JS -->
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Key Objects Page -->
        <div id="page-objects" class="page-content hidden">
            <h2 class="text-4xl font-extrabold text-white mb-6">Key Objects – The Tools of Destruction</h2>
            <div class="bg-gray-800 rounded-lg shadow-xl overflow-hidden">
                <table class="w-full">
                    <thead>
                        <tr>
                            <th>Object</th>
                            <th>Description</th>
                            <th>Significance</th>
                        </tr>
                    </thead>
                    <tbody id="objects-table-body">
                        <!-- Object rows will be dynamically inserted here by JS -->
                    </tbody>
                </table>
            </div>
        </div>
        
        <!-- Ships Page -->
        <div id="page-ships" class="page-content hidden">
            <h2 class="text-4xl font-extrabold text-white mb-6">Ships – Official and Fancanon Relationships</h2>
            <div class="bg-gray-800 rounded-lg shadow-xl overflow-hidden">
                <table class="w-full">
                    <thead>
                        <tr>
                            <th>Ship Name</th>
                            <th>Characters</th>
                            <th>Dynamic and Context</th>
                        </tr>
                    </thead>
                    <tbody id="ships-table-body">
                        <!-- Ship rows will be dynamically inserted here by JS -->
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Fun Facts Page -->
        <div id="page-funfacts" class="page-content hidden">
            <h2 class="text-4xl font-extrabold text-white mb-6">Headcanons & Fun Facts (Click to Reveal)</h2>
            <p class="text-gray-400 mb-8">Click on any card to reveal the hidden Headcanon or Fun Fact.</p>
            
            <div class="space-y-6" id="funfacts-list">
                <!-- Fun facts will be dynamically inserted here by JS -->
            </div>
        </div>
        
        <!-- Summaries Page -->
        <div id="page-summaries" class="page-content hidden">
            <h2 class="text-4xl font-extrabold text-white mb-6">Season Summaries – The Recap</h2>
            <div class="space-y-8">
                <div class="bg-gray-800 p-6 rounded-lg shadow-xl">
                    <h3 class="text-2xl font-semibold text-red-300 mb-3">Season 1: Star Lab Hell (2014)</h3>
                    <p class="text-gray-300 leading-relaxed italic mb-4">
                        <strong>Atmosphere Song:</strong> "Hey Kids" - Molina
                    </p>
                    <p class="text-gray-300 leading-relaxed">
                        The first season is confined to the underground Star Lab in Kobe. The atmosphere is defined by the routine cruelty of Akira and his staff (Candice, the cruel enforcer, and Viktor, the moral outlier). <strong>Volkov (001)</strong>, hardened by years of abuse and infused with maximum Ketamine, is a withdrawn but intensely loyal soldier. His life is irrevocably changed by the arrival of <strong>Yukino (006)</strong>, Akira's daughter, whose unwavering optimism breaks through his emotional walls, forging their exclusive bond (VolkIno). The conflict escalates with Mira's attempts to escape, culminating in a botched experiment involving Volkov and Inkei Kureiji. This event triggers the Ketamine biohazard, leading to the contamination of the entire lab and the start of the nationwide apocalypse.
                    </p>
                </div>
                <div class="bg-gray-800 p-6 rounded-lg shadow-xl">
                    <h3 class="text-2xl font-semibold text-red-300 mb-3">Season 2: The World is Broken (2015)</h3>
                    <p class="text-gray-300 leading-relaxed italic mb-4">
                        <strong>Atmosphere Song:</strong> "Freak" - Sub Urban
                    </p>
                    <p class="text-gray-300 leading-relaxed">
                        One year later, Japan is isolated, frozen, and infested with 'immortal corpses'—contaminates whose Ketamine-induced regeneration prevents permanent death. Volkov, Yukino, Amaya, and Yumi are forced into a desperate survival game, forming alliances with newcomers like Airadi, Soyuko, and Rūku. They face a relentless war against the environment and human antagonists, including the unhinged Inkei and the chaotic team led by Mike Panczyszyn. Season 2 is a test of resilience: can their emotional bonds survive the extreme cold, the immortal threat, and the surrounding madness? The narrative heavily features the psychological toll of Volkov's rumored 'death,' which hints at a profound, permanent emotional or physical entrapment.
                    </p>
                </div>
            </div>
        </div>
        
    </main>

    <!-- Character Detail Modal -->
    <div id="modal-backdrop" class="modal-backdrop hidden opacity-0">
        <div id="modal-content" class="modal-content transform scale-95 opacity-0 transition-all duration-300">
            <!-- Modal content will be dynamically inserted here by JS -->
        </div>
    </div>
    
    <!-- JavaScript Logic -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {

            // Fonction utilitaire pour remplacer les astérisques par des balises <strong>
            function formatTextForHtml(text) {
                if (typeof text !== 'string') return text;
                // Remplace *texte* par <strong>texte</strong>
                return text.replace(/\*([^*]+)\*/g, '<strong>$1</strong>');
            }
            
            // --- DATABASE ---
            const loreData = {
                characters: {
                    s1_main: [
                        { id: 'volkov', name: 'Volkov Palszaack (Exp. 001)', birthName: 'Rozephin', role: 'The Broken Soldier / The Protector', desc: '5\'7", Blonde hair, Bloodshot red eyes. Scar on the left cheek.', mbti: 'ISTP', astro: 'Scorpio', drinker: 'Pure Vodka', music: 'Creep - Radiohead', dynamic: 'A soldier destroyed by lab abuse, whose loyalty to Yukino is absolute. Highest Ketamine dosage. Hides extreme sensitivity beneath a frozen exterior.' },
                        { id: 'yukino', name: 'Yukino Saïoto (Exp. 006)', role: 'The Light / The Forced Optimist', desc: '5\'4", Short blonde hair, Dark eyes. Tanned skin. Colorful braces.', mbti: 'ENFP', astro: 'Gemini', drinker: 'Sweet Liqueurs (Peach)', music: 'Mind Brand - MARETU', dynamic: 'Akira\'s daughter. Her optimism is her defense mechanism and the group\'s hope. Arrived in 2010. She is Volkov\'s emotional center.' },
                        { id: 'amaya', name: 'Amaya Gouzvitch', role: 'The Favorite / The Silent Observer', desc: 'Short brown hair, Violet eyes (Ketamine effect). Wears a headband.', mbti: 'INFJ', astro: 'Cancer', drinker: 'Iced Tea', music: 'Sweater Weather - The Neighbourhood', dynamic: 'Akira\'s preferred subject. Affectionate with Yumi, but mysterious. She notices everything and judges silently.' },
                        { id: 'yumi', name: 'Yumi Shimizu', role: 'The Created / Wolf Mutation', desc: 'Short, curly hair. **Wolf Ears**. Often silent, highly feral.', mbti: 'ISFP', astro: 'Aries', drinker: 'Warm Milk', music: 'Cradles - Sub Urban', dynamic: 'Created from Yukino\'s genes and Wolf DNA + Ketamine at age 11. She represents the group\'s animalistic, wild side.' },
                        { id: 'mira', name: 'Mira Strawship', role: 'The Manipulator / The Opportunist', desc: 'Long brown hair (often tied up), Green eyes.', mbti: 'ESTP', astro: 'Leo', drinker: 'Expensive Cocktails', music: 'Dumb Dumb Dumb - Mazie', dynamic: 'Uses others to escape or advance. Indirectly played a role in Volkov\'s aggression. Highly untrustworthy.' }
                    ],
                    s1_personnel: [
                        { id: 'akira', name: 'Akira Star', role: 'Antagonist / The Narcissistic Scientist', desc: '5\'10", Black hair, Blue eyes. Physically stuck at 34 years old (since 2000).', mbti: 'INTJ', astro: 'Aquarius', drinker: 'Expensive Red Wine', music: 'Never Wanted to Dance - MSI', dynamic: 'Obsessed with the "objective" study of humanity. Discovered Ketamine in 1985. Yukino\'s father. Cold and terrifying.' },
                        { id: 'candice', name: "Candice Saïoto", role: 'Personnel / The Torturer', desc: 'Masako\'s twin sister.', mbti: 'ISTJ', astro: 'Capricorn', drinker: 'Rum and Coke (for courage)', music: 'Back to Friends - Sombr.', dynamic: 'Icy executor, enjoys abusing the children. Emotionless, follows orders.' },
                        { id: 'viktor', name: 'Viktor Smirnovv', role: 'The Moral Scientist', desc: 'Far too kind for this place.', mbti: 'INFP', astro: 'Pisces', drinker: 'Light Beer (to forget)', music: 'TBC', dynamic: 'The only one who tried to be benevolent. Was responsible for the firing of the scientist who assaulted Volkov.' },
                        { id: 'masako', name: 'Masako Saïoto', role: "Akira's Lost Love", desc: 'Died in 2004 (Hemorrhage).', mbti: 'TBC', astro: 'TBC', drinker: 'TBC', music: 'TBC', dynamic: 'The only person who made Akira human. Mother of Yukino and Elliot.' },
                        { id: 'elliot', name: 'Elliot T. Saïoto', role: "Akira's Tragedy", desc: 'Died in 2004 (Suicide).', mbti: 'TBC', astro: 'TBC', drinker: 'TBC', music: 'TBC', dynamic: 'Masako\'s son. Committed suicide due to grief, abuse, and identity issues (He was Gay).' }
                    ],
                    s2_core: [
                        { id: 'volkov_s2', name: 'Volkov Palszaack', age: 16, role: 'Fighter / Group Tank', desc: '(Same details as S1)', mbti: 'ISTP', astro: 'Scorpio', drinker: 'Pure Vodka', music: 'Creep - Radiohead', dynamic: 'Immortality + Rage = Danger to the corpses.' },
                        { id: 'yukino_s2', name: 'Yukino Saïoto', age: 15, role: 'The Emotional Anchor', desc: '(Same details as S1)', mbti: 'ENFP', astro: 'Gemini', drinker: 'Sweet Liqueurs (Peach)', music: 'Mind Brand - MARETU', dynamic: 'Guardian of hope and cohesion, even if she has to lie sometimes to maintain it.' },
                        { id: 'airadi', name: 'Airadi Kaisso', age: 21, role: 'Reliable Ally', desc: 'Chestnut hair (braids) with two blonde streaks. Brown-yellow eyes.', mbti: 'ESFJ', astro: 'TBC', drinker: 'White Wine (standard)', music: 'TBC', dynamic: 'Supportive, loyal, but slightly clumsy. A key pillar for the team.' },
                        { id: 'amaya_s2', name: 'Amaya Gouzvitch', age: 15, role: 'Key Ally', desc: '(Same details as S1)', mbti: 'INFJ', astro: 'Cancer', drinker: 'Iced Tea', music: 'Sweater Weather - The Neighbourhood', dynamic: 'Her observational skills are vital in S2. She quickly gauges moods and situations.' },
                        { id: 'yumi_s2', name: 'Yumi Shimizu', age: 15, role: 'The Wild Card', desc: '(Same details as S1)', mbti: 'ISFP', astro: 'Aries', drinker: 'Warm Milk', music: 'Cradles - Sub Urban', dynamic: 'Her Wolf mutation makes her a unique tracker and fighter.' }
                    ],
                    s2_antag: [
                        { id: 'soyuko', name: 'Soyuko Oki', age: '25-26', role: 'The Unstable "Mom"', desc: 'Simple appearance, seems harmless.', mbti: 'ISFJ', astro: 'TBC', drinker: 'Sake', music: 'TBC', dynamic: 'Hyper-protective of the group, but loses control when armed. A walking danger to everyone.' },
                        { id: 'ruku', name: 'Rūku', age: 'TBC', role: "The Pragmatic Pilot", desc: 'Knows how to fly planes and fix engines.', mbti: 'ESTP', astro: 'TBC', drinker: 'Dry Whisky', music: 'TBC', dynamic: 'Inkei\'s friend. Pragmatic, he tries to limit the damage caused by Inkei\'s madness.' },
                        { id: 'inkei', name: 'Inkei Kureiji', age: 'TBC', role: 'The Derailed Subject', desc: 'Black hair with green reflections, Black-Red eyes.', mbti: 'INTP', astro: 'TBC', drinker: 'Absinthe', music: 'Bakenohana', dynamic: 'Failed experiment. Suicidal, maniacal, and frankly dangerous. He is the source of permanent chaos.' },
                        { id: 'mike', name: 'Mike Panczyszyn', age: 'TBC', role: 'The Polish Bully', desc: 'Very tall (6\'4"). Polish.', mbti: 'ESTJ', astro: 'TBC', drinker: 'Cheap Vodka', music: 'TBC', dynamic: 'A major pain who constantly seeks trouble with Volkov\'s group.' }
                    ]
                },
                locations: [
                    // Mise à jour pour inclure les balises <strong>
                    { name: 'Star Lab', desc: 'A high-tech research center, hidden underground in <strong>Kobe</strong>, Japan.', func: '<strong>Vibe:</strong> The lab of hell. <strong>Function:</strong> Site of all Ketamine experiments and Season 1 abuse.' },
                    { name: 'Kobe, Japan', desc: 'A large port city, chosen for its tech infrastructure. In S2, it is frozen and devastated.', func: 'The central setting of the story. Its port allows the country to be cut off from the world in S2.' },
                    { name: 'Cambrai, France', desc: "Akira's (aka Etienne's) childhood city, from 1966 to 1985.", func: 'The origin of Akira\'s trauma and detachment. Where he began his descent into obsession.' },
                    { name: 'The Frozen Kobe Port', desc: 'In S2, it is a graveyard of ships trapped in ice. Extremely dangerous.', func: 'Strategic zone for survival and potentially the only escape route. Full of immortal corpses.' },
                ],
                objects: [
                    // Mise à jour pour inclure les balises <strong>
                    { name: 'Ketamine', desc: 'A potent purple powder, discovered in 1985.', importance: 'Grants <strong>unstable immortality</strong> via supercharged adrenaline-based self-repair. It creates the "immortal corpses" of S2. The source of all the mess.' },
                    { name: "Akira's Notebooks", desc: "Tons of notebooks where Akira documented everything: human behavior, emotions, even murders.", importance: "The archive of his madness and philosophy. Could be disastrous if it falls into the wrong hands." },
                    { name: 'Experiment Uniforms', desc: 'Gray lab attire worn under a white short/t-shirt set. Subjects are barefoot.', importance: 'Symbol of their <strong>dehumanization</strong> in the Lab. Absolute tragedy.' }
                ],
                ships: [
                    // Mise à jour pour inclure les balises <strong>
                    { name: 'VolkIno', chars: 'Volkov Palszaack (Rozephin) x Yukino Saïoto', dynamic: '<strong>The Contradictory Anchor.</strong> Initially, Volkov hates her for being too cheerful, then she becomes his only emotional attachment. It\'s a deeply exclusive, fusion relationship; he is her shield, she is his reason to live.' },
                    { name: 'MasAkira', chars: 'Masako x Akira Star', dynamic: '<strong>The Extinguished Flame.</strong> The only time Akira was human and in love. Masako was his oxygen. Her death in 2004 pushed him back into his obsession with immortality and objectivity.' },
                    { name: 'Candiktor', chars: 'Candice x Viktor Smirnovv', dynamic: '<strong>Ideological Tension.</strong> Zero chemistry, just hate between the executing brute and the scientist who still has a conscience. A highly toxic duo.' },
                    { name: 'Ellumi', chars: 'Elliot T. Saïoto x Sumi', dynamic: '<strong>The Lost Link.</strong> Sumi is a character only seen in flashbacks. Their relationship shows how fragile Elliot was before committing suicide due to abuse and difficulty accepting his identity.' }
                ],
                funFacts: [
                    { fact: "Akira and Candice were originally planned to be in a romantic relationship. This would have added another layer of toxicity, but it was cut to focus on Akira's singular obsession with Masako and his work.", type: "Behind the Scenes" },
                    { fact: "Volkov absolutely loves Monster and Red Bull (he drinks only these to stay awake or because they remind him of adrenaline).", type: "Personal Headcanon" },
                    { fact: "Most main characters are inspired by real people known by the show's creator, making the lore deeply personal and intense.", type: "Behind the Scenes" },
                    { fact: "Yukino is so obsessed with pop culture (like anime and idols) that even in the middle of the frozen apocalypse, she hums theme songs to keep the group's spirits up.", type: "Personal Headcanon" },
                    { fact: "Amaya has a secret collection of pebbles and small objects she found in the Lab; she believes they bring her luck.", type: "Personal Headcanon" },
                    { fact: "The name 'Volkov Palszaack' is a blend of Russian (Volkov) and Polish (Palszaack) to reflect his background as an international experimental subject.", type: "Detailed Lore" }
                ]
            };
            
            // --- PAGE NAVIGATION ---
            const navLinks = document.querySelectorAll('.nav-link');
            const pages = document.querySelectorAll('.page-content');

            function showPage(pageId) {
                pages.forEach(page => page.classList.add('hidden'));
                document.getElementById(pageId).classList.remove('hidden');
                
                navLinks.forEach(link => {
                    link.classList.toggle('active', link.dataset.page === pageId.replace('page-', ''));
                });
            }

            navLinks.forEach(link => {
                link.addEventListener('click', () => showPage('page-' + link.dataset.page));
            });

            // --- CHARACTER PAGE LOGIC ---
            const tabButtons = document.querySelectorAll('.tab-button');
            const tabContents = document.querySelectorAll('.tab-content');

            tabButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const tabId = button.dataset.tab;
                    
                    tabContents.forEach(content => content.classList.add('hidden'));
                    document.getElementById('tab-content-' + tabId).classList.remove('hidden');
                    
                    tabButtons.forEach(btn => btn.classList.remove('active'));
                    button.classList.add('active');
                });
            });

            // --- DYNAMIC CONTENT BUILDERS ---
            
            function createCharacterCard(char) {
                const placeholderText = char.name.split(' ')[0];
                return `
                    <div class="character-card">
                        <img src="https://placehold.co/400x400/1A202C/ef4444?text=${placeholderText}&font=inter" alt="Placeholder for ${char.name}" class="w-full h-56 object-cover rounded-t-lg">
                        <div class="p-5">
                            <h4 class="text-xl font-bold text-white">${char.name.substring(0, char.name.indexOf('(') > 0 ? char.name.indexOf('(') : char.name.length)}</h4>
                            <p class="text-sm text-red-300 mb-2">${char.role}</p>
                            <p class="text-gray-400 text-sm truncate mb-4">${char.desc}</p>
                            <button class="view-details-btn w-full py-2 px-4 bg-red-600 hover:bg-red-700 text-white font-semibold rounded-lg shadow-md transition duration-200" data-char-id="${char.id}">
                                View Full Profile
                            </button>
                        </div>
                    </div>
                `;
            }

            function buildCharacterGrids() {
                document.getElementById('s1-main-grid').innerHTML = loreData.characters.s1_main.map(createCharacterCard).join('');
                document.getElementById('s1-personnel-grid').innerHTML = loreData.characters.s1_personnel.map(createCharacterCard).join('');
                document.getElementById('s2-core-grid').innerHTML = loreData.characters.s2_core.map(createCharacterCard).join('');
                document.getElementById('s2-antag-grid').innerHTML = loreData.characters.s2_antag.map(createCharacterCard).join('');
            }
            
            function buildLocationsTable() {
                const tbody = document.getElementById('locations-table-body');
                tbody.innerHTML = loreData.locations.map(loc => `
                    <tr>
                        <td class="font-semibold">${formatTextForHtml(loc.name)}</td>
                        <td>${formatTextForHtml(loc.desc)}</td>
                        <td>${formatTextForHtml(loc.func)}</td>
                    </tr>
                `).join('');
            }

            function buildObjectsTable() {
                const tbody = document.getElementById('objects-table-body');
                tbody.innerHTML = loreData.objects.map(obj => `
                    <tr>
                        <td class="font-semibold">${formatTextForHtml(obj.name)}</td>
                        <td>${formatTextForHtml(obj.desc)}</td>
                        <td>${formatTextForHtml(obj.importance)}</td>
                    </tr>
                `).join('');
            }

            function buildShipsTable() {
                const tbody = document.getElementById('ships-table-body');
                tbody.innerHTML = loreData.ships.map(ship => `
                    <tr>
                        <td class="font-semibold text-red-300">${formatTextForHtml(ship.name)}</td>
                        <td>${formatTextForHtml(ship.chars)}</td>
                        <td>${formatTextForHtml(ship.dynamic)}</td>
                    </tr>
                `).join('');
            }
            
            function createFunFactCard(fact, index) {
                // Fun Fact card is initially collapsed
                return `
                    <div class="fun-fact-card collapsed" data-index="${index}">
                        <span class="text-xs font-bold uppercase text-red-400">${fact.type}</span>
                        <h4 class="text-lg font-bold text-white mt-1">Secret Headcanon #${index + 1}</h4>
                        <div class="content">
                            <p class="text-gray-200 mt-3 pt-3 border-t border-gray-700">${formatTextForHtml(fact.fact)}</p>
                        </div>
                        <p class="reveal-prompt" data-state="collapsed">Click to Reveal</p>
                    </div>
                `;
            }
            
            function buildFunFactsList() {
                const list = document.getElementById('funfacts-list');
                list.innerHTML = loreData.funFacts.map(createFunFactCard).join('');
                
                // Add event listeners for toggling visibility
                document.querySelectorAll('.fun-fact-card').forEach(card => {
                    card.addEventListener('click', toggleFunFact);
                });
            }

            function toggleFunFact(event) {
                const card = event.currentTarget;
                const prompt = card.querySelector('.reveal-prompt');
                
                if (card.classList.contains('collapsed')) {
                    card.classList.remove('collapsed');
                    card.classList.add('expanded');
                    prompt.textContent = 'Click to Hide';
                } else {
                    card.classList.remove('expanded');
                    card.classList.add('collapsed');
                    prompt.textContent = 'Click to Reveal';
                }
            }


            // --- MODAL LOGIC ---
            const modalBackdrop = document.getElementById('modal-backdrop');
            const modalContent = document.getElementById('modal-content');
            
            function findCharacterById(id) {
                for (const key in loreData.characters) {
                    const found = loreData.characters[key].find(char => char.id === id);
                    if (found) return found;
                }
                return null;
            }

            function showCharacterModal(charId) {
                const char = findCharacterById(charId);
                if (!char) return;
                
                const placeholderText = char.name.split(' ')[0];
                // Using the new Red accent color for the placeholder image
                const placeholderImg = `https://placehold.co/600x400/1A202C/ef4444?text=${placeholderText}&font=inter`;

                modalContent.innerHTML = `
                    <div class="relative">
                        <img src="${placeholderImg}" alt="${char.name}" class="w-full h-64 object-cover rounded-t-lg">
                        <button id="modal-close-btn" class="absolute top-4 right-4 p-2 bg-black/50 rounded-full hover:bg-black/80 transition-colors">
                            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                        </button>
                    </div>
                    <div class="p-6">
                        <h2 class="text-3xl font-extrabold text-white mb-1">${formatTextForHtml(char.name)}</h2>
                        <p class="text-lg text-red-300 font-semibold mb-6">${formatTextForHtml(char.role)}</p>
                        
                        <h3 class="text-xl font-bold text-red-400 mb-3 border-b border-gray-700 pb-1">Physical Details & Vibe</h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-y-4 gap-x-8 mb-6">
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Physical Description</h4>
                                <p class="text-gray-200">${formatTextForHtml(char.desc)}</p>
                            </div>
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Birth Name</h4>
                                <p class="text-gray-200">${formatTextForHtml(char.birthName) || 'Unknown / Not Relevant'}</p>
                            </div>
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">MBTI / Psycho Vibe</h4>
                                <p class="text-gray-200">${formatTextForHtml(char.mbti) || 'TBC (To Be Confirmed)'}</p>
                            </div>
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Astrological Sign (for fun)</h4>
                                <p class="text-gray-200">${formatTextForHtml(char.astro) || 'TBC'}</p>
                            </div>
                            ${char.age ? `
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Age (S2)</h4>
                                <p class="text-gray-200">${formatTextForHtml(char.age)}</p>
                            </div>` : ''}
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Favorite Drink</h4>
                                <p class="text-gray-200">${formatTextForHtml(char.drinker) || 'N/A'}</p>
                            </div>
                        </div>

                        <h3 class="text-xl font-bold text-red-400 mb-3 border-b border-gray-700 pb-1">Music & Background</h3>
                        <div class="space-y-3 mb-6">
                            ${char.music ? `
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Representing Song</h4>
                                <p class="text-gray-200 italic font-medium">${formatTextForHtml(char.music)}</p>
                            </div>` : ''}
                            <div>
                                <h4 class="text-sm font-bold uppercase text-gray-400 mb-1">Key Dynamic / Core Drama</h4>
                                <p class="text-gray-200 leading-relaxed">${formatTextForHtml(char.dynamic)}</p>
                            </div>
                        </div>
                        
                    </div>
                `;
                
                modalBackdrop.classList.remove('hidden');
                setTimeout(() => {
                    modalBackdrop.classList.remove('opacity-0');
                    modalContent.classList.remove('opacity-0', 'scale-95');
                }, 10);
                
                document.getElementById('modal-close-btn').addEventListener('click', hideCharacterModal);
            }
            
            function hideCharacterModal() {
                modalBackdrop.classList.add('opacity-0');
                modalContent.classList.add('opacity-0', 'scale-95');
                setTimeout(() => {
                    modalBackdrop.classList.add('hidden');
                }, 300);
            }

            // Close modal on backdrop click
            modalBackdrop.addEventListener('click', (e) => {
                if (e.target === modalBackdrop) {
                    hideCharacterModal();
                }
            });
            
            // Event delegation for character card clicks
            document.getElementById('content-area').addEventListener('click', (e) => {
                const button = e.target.closest('.view-details-btn');
                if (button) {
                    showCharacterModal(button.dataset.charId);
                }
            });

            // --- INITIALIZE APP ---
            buildCharacterGrids();
            buildLocationsTable();
            buildObjectsTable();
            buildShipsTable();
            buildFunFactsList();
            showPage('page-home');
        });
    </script>
</body>
</html>
