# igor-presentation
Black &amp; gold/ Igor Josifov
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Igor Josifov Studio | Paris</title>
    <link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;1,400&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --accent: #c5a059;
            --bg: #050505;
            --card-bg: #0f0f0f;
            --text: #e0e0e0;
            --text-muted: #888;
        }
        body { background: #000; color: var(--text); font-family: 'Inter', sans-serif; margin: 0; padding: 20px; line-height: 1.6; }
        
        .nav { 
            display: flex; 
            justify-content: center; 
            gap: 20px; 
            margin-bottom: 30px; 
            position: sticky; 
            top: 0; 
            background: rgba(0,0,0,0.8); 
            padding: 15px; 
            backdrop-filter: blur(10px);
            z-index: 100;
        }
        .nav button { 
            background: none; border: 1px solid #333; color: var(--text-muted); 
            padding: 8px 16px; cursor: pointer; border-radius: 4px; transition: 0.3s;
            font-size: 12px; text-transform: uppercase; letter-spacing: 1px;
        }
        .nav button.active { color: var(--accent); border-color: var(--accent); background: rgba(197, 160, 89, 0.1); }

        .page-container { max-width: 900px; margin: 0 auto; background: var(--bg); border: 1px solid #1a1a1a; min-height: 90vh; }
        .view { padding: 60px; }
        .hidden { display: none; }

        /* Typography */
        h1, h2, h3 { font-family: 'EB Garamond', serif; font-weight: 400; color: #fff; margin-top: 0; }
        .studio-header { text-align: center; border-bottom: 1px solid #222; padding-bottom: 40px; margin-bottom: 40px; }
        .studio-name { font-size: 32px; letter-spacing: 6px; text-transform: uppercase; margin-bottom: 10px; }
        .address { font-size: 11px; letter-spacing: 2px; color: var(--text-muted); text-transform: uppercase; }
        
        .badge { display: inline-block; background: var(--accent); color: #000; padding: 2px 10px; font-size: 10px; font-weight: bold; text-transform: uppercase; margin-bottom: 20px; }

        /* Content Blocks */
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; }
        .info-block { margin-bottom: 30px; }
        .info-label { font-size: 10px; color: var(--accent); text-transform: uppercase; letter-spacing: 2px; display: block; margin-bottom: 5px; }

        /* Print Specifics */
        .print-card { border: 1px solid #222; padding: 20px; border-radius: 2px; transition: 0.3s; }
        .print-card:hover { border-color: var(--accent); }
        .link-btn { display: inline-block; margin-top: 20px; color: var(--accent); text-decoration: none; border-bottom: 1px solid var(--accent); font-size: 13px; transition: 0.3s; }
        .link-btn:hover { letter-spacing: 1px; }

        @media (max-width: 768px) { .grid { grid-template-columns: 1fr; } .view { padding: 30px; } }
        @media print { .nav { display: none; } .page-container { border: none; } }
    </style>
</head>
<body>

<div class="nav">
    <button onclick="show('residency')" id="btn-residency" class="active">Embassy Residency</button>
    <button onclick="show('prints')" id="btn-prints">Limited Prints</button>
    <button onclick="window.print()">Download PDF</button>
</div>

<div class="page-container">
    
    <!-- HEADER (Visible on both) -->
    <div class="studio-header">
        <div class="studio-name">Igor Josifov Studio</div>
        <div class="address">
            Embassy of the Republic of N. Macedonia<br>
            5, rue de la Faisanderie, 75116 Paris, France
        </div>
    </div>

    <!-- VIEW 1: RESIDENCY & FILM FUND -->
    <div id="view-residency" class="view">
        <span class="badge">Special Exhibition Period: Dec 2025 – Mar 2026</span>
        <h2>The Reclamation & Mural Commission</h2>
        
        <div class="grid">
            <div class="info-block">
                <span class="info-label">The Project</span>
                <p>Following a landmark legal victory in mid-2025, Igor Josifov has consolidated a decade of recovered works in Paris. As the chosen artist of the Macedonian Department of Education, Josifov is currently creating a permanent mural and exhibiting recovered relics from his USA archives.</p>
            </div>
            <div class="info-block">
                <span class="info-label">The Documentary</span>
                <p>Proceeds from all acquisitions during this period directly fund <strong>"Body of Fire,"</strong> a documentary film chronicling the eight-year legal battle and the behind-the-scenes journey of reclaiming artistic identity.</p>
            </div>
        </div>

        <div style="background: #111; padding: 30px; border-left: 3px solid var(--accent); margin-top: 20px;">
            <span class="info-label">Call to Action</span>
            <p style="font-family: 'EB Garamond'; font-size: 20px; font-style: italic; margin-bottom: 10px;">
                "Supporting this phase of the studio allows us to document the reclamation of institutional art history."
            </p>
            <a href="https://igorjosifov.org/call-to-action" class="link-btn">View Official Call to Action</a>
        </div>

        <div style="margin-top: 60px; border-top: 1px solid #222; padding-top: 20px; font-size: 12px; color: var(--text-muted);">
            Contact: Flavia Oros, Studio Director
        </div>
    </div>

    <!-- VIEW 2: LIMITED EDITION PRINTS -->
    <div id="view-prints" class="view hidden">
        <span class="badge">Support the Film Fund</span>
        <h2>Museum Quality Signed Prints</h2>
        <p>A curated collection of translucent glass sculptures and selected artworks from the Embassy exhibition. Each print is signed and numbered, contributing to the production of the <em>Body of Fire</em> documentary.</p>

        <div class="grid" style="margin-top: 40px;">
            <div class="print-card">
                <h3>The Sculpture Series</h3>
                <p style="font-size: 13px; color: var(--text-muted);">Captured light studies of Josifov's translucent glass works. Printed on archival cotton rag.</p>
                <a href="https://www.artfire.store/" class="link-btn">Visit Store</a>
            </div>
            <div class="print-card">
                <h3>Recovery Relics</h3>
                <p style="font-size: 13px; color: var(--text-muted);">High-resolution prints of works recovered from the USA and Germany archives (2025).</p>
                <a href="https://www.artfire.store/" class="link-btn">Visit Store</a>
            </div>
        </div>

        <div style="text-align: center; margin-top: 80px; padding: 40px; border: 1px dashed #333;">
            <span class="info-label" style="display: block; margin-bottom: 20px;">Institutional Link</span>
            <h3 style="margin: 0;">www.artfire.store</h3>
            <p style="font-size: 12px; color: var(--text-muted);">Secure acquisitions for global shipping.</p>
        </div>

        <div style="margin-top: 60px; border-top: 1px solid #222; padding-top: 20px; font-size: 12px; color: var(--text-muted);">
            Contact: Flavia Oros, Studio Representative
        </div>
    </div>

</div>

<script>
    function show(view) {
        document.getElementById('view-residency').classList.add('hidden');
        document.getElementById('view-prints').classList.add('hidden');
        document.getElementById('btn-residency').classList.remove('active');
        document.getElementById('btn-prints').classList.remove('active');
        
        document.getElementById('view-' + view).classList.remove('hidden');
        document.getElementById('btn-' + view).classList.add('active');
    }
</script>

</body>
</html>

