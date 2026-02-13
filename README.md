<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculator Producție & Procent</title>
    <style>
        body { font-family: sans-serif; padding: 10px; background: #0f172a; color: white; }
        .card { background: #1e293b; padding: 15px; border-radius: 12px; max-width: 500px; margin: auto; }
        h2 { text-align: center; color: #22d3ee; margin-bottom: 15px; font-size: 1.2rem; }
        .section { background: #334155; padding: 12px; border-radius: 8px; margin-bottom: 12px; }
        .row { display: flex; gap: 5px; margin-bottom: 8px; flex-wrap: wrap; border-bottom: 1px solid #475569; padding-bottom: 8px; }
        label { display: block; font-size: 11px; color: #94a3b8; margin-bottom: 4px; }
        input, select { background: #1e293b; color: white; border: 1px solid #475569; padding: 8px; border-radius: 4px; font-size: 14px; width: 100%; box-sizing: border-box; }
        .btn-add { background: #10b981; color: white; border: none; padding: 10px; border-radius: 6px; width: 100%; cursor: pointer; font-weight: bold; margin-bottom: 10px; }
        .btn-calc { background: #22d3ee; color: #0f172a; border: none; padding: 15px; border-radius: 8px; width: 100%; font-weight: bold; font-size: 18px; cursor: pointer; }
        .res-area { margin-top: 15px; padding: 15px; background: #000; border: 2px solid #22d3ee; border-radius: 8px; text-align: center; display: none; }
        .val-mare { font-size: 36px; color: #22d3ee; font-weight: bold; display: block; margin: 5px 0; }
        .del-btn { background: #ef4444; border: none; color: white; padding: 5px 10px; border-radius: 4px; cursor: pointer; }
    </style>
</head>
<body>

<div class="card">
    <h2>Calculator Eficiență %</h2>

    <div class="section">
        <div style="display: flex; gap: 10px;">
            <div style="flex: 1;">
                <label>Ore Schimb (ex: 7.5):</label>
                <input type="number" id="ore_lucrate" step="0.1" value="7.5">
            </div>
            <div style="flex: 1;">
                <label>Nr. Persoane:</label>
                <input type="number" id="global_pers" value="4">
            </div>
        </div>
    </div>

    <div class="section">
        <span style="font-weight: bold; color: #38bdf8; font-size: 13px;">Activități (Etichete/Schimburi)</span>
        <div id="lista-activitati">
            <div class="row">
                <div style="flex: 2; min-width: 100px;"><label>Nume</label><input type="text" value="Etichete"></div>
                <div style="flex: 1;"><label>Buc/Min</label><input type="number" class="val" value="0"></div>
                <div style="flex: 1;"><label>Coef.</label><input type="number" class="coef" step="0.01" value="0"></div>
                <div style="flex: 2;">
                    <label>Mod</label>
                    <select class="tip">
                        <option value="punctaj">Înmulțește (x1.35)</option>
                        <option value="timp">Scade din Timp</option>
                    </select>
                </div>
            </div>
        </div>
        <button class="btn-add" onclick="adaugRand()">+ ADAUGĂ ACTIVITATE</button>
    </div>

    <div class="section">
        <span style="font-weight: bold; color: #6366f1; font-size: 13px;">Lăzi (Direct Buc x Coef)</span>
        <div id="lista-lazi"></div>
        <button class="btn-add" style="background:#6366f1" onclick="adaugLazi()">+ ADAUGĂ LĂZI</button>
    </div>

    <button class="btn-calc" onclick="calculeaza()">SOCATE REZULTATUL</button>

    <div id="rezultat" class="res-area">
        <div style="color: #94a3b8; font-size: 14px;">PROCENT REALIZAT:</div>
        <span id="procent-final" class="val-mare">0%</span>
        <div style="color: #94a3b8; font-size: 13px; margin-top: 10px;">Punctaj Total: <span id="total-punctaj" style="color:white">0</span></div>
        <div style="color: #94a3b8; font-size: 13px;">Timp Lucru Net: <span id="timp-n" style="color:white">0</span> min</div>
    </div>
</div>

<script>
function adaugRand() {
    const div = document.createElement('div');
    div.className = 'row';
    div.innerHTML = `<div style="flex: 2; min-width: 100px;"><input type="text" placeholder="Ex: Umbaun"></div><div style="flex: 1;"><input type="number" class="val" value="0"></div><div style="flex: 1;"><input type="number" class="coef" step="0.01" value="0"></div><div style="flex: 2;"><select class="tip"><option value="punctaj">Înmulțește (x1.35)</option><option value="timp">Scade din Timp</option></select></div><button class="del-btn" onclick="this.parentElement.remove()">X</button>`;
    document.getElementById('lista-activitati').appendChild(div);
}

function adaugLazi() {
    const div = document.createElement('div');
    div.className = 'row';
    div.innerHTML = `<div style="flex: 2;"><input type="text" placeholder="Sort Lăzi"></div><div style="flex: 1;"><input type="number" class="l-buc" value="0"></div><div style="flex: 1;"><input type="number" class="l-coef" step="0.01" value="0"></div><button class="del-btn" onclick="this.parentElement.remove()">X</button>`;
    document.getElementById('lista-lazi').appendChild(div);
}

function calculeaza() {
    let ore = parseFloat(document.getElementById('ore_lucrate').value || 0);
    let nrPers = parseFloat(document.getElementById('global_pers').value || 1);
    let timpBazaEchipa = ore * 60 * nrPers; // Ex: 450 x 4 = 1800
    
    let timpDeScazut = 0;
    let punctajTotal = 0;
    const premieProcent = 1.35;

    // Activități
    document.querySelectorAll('#lista-activitati .row').forEach(r => {
        let val = parseFloat(r.querySelector('.val').value || 0);
        let coef = parseFloat(r.querySelector('.coef').value || 0);
        let tip = r.querySelector('.tip').value;
        if (tip === "timp") { timpDeScazut += (val * nrPers); } 
        else { punctajTotal += (val * coef * premieProcent * nrPers); }
    });

    // Lăzi
    document.querySelectorAll('#lista-lazi .row').forEach(r => {
        let buc = parseFloat(r.querySelector('.l-buc').value || 0);
        let coef = parseFloat(r.querySelector('.l-coef').value || 0);
        punctajTotal += (buc * coef);
    });

    let timpNet = timpBazaEchipa - timpDeScazut;
    let procentFinal = (timpNet > 0) ? (punctajTotal / timpNet) * 100 : 0;

    document.getElementById('procent-final').innerText = procentFinal.toFixed(1) + "%";
    document.getElementById('total-punctaj').innerText = punctajTotal.toFixed(2);
    document.getElementById('timp-n').innerText = timpNet.toFixed(0);
    document.getElementById('rezultat').style.display = 'block';
}
</script>
</body>
</html>
