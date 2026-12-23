<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>AI Hub v2</title>
  <style>
    :root { --bg:#0b0f17; --card:#131a26; --text:#e6edf7; --muted:#8fa0b8; --accent:#4f8cff; --border:#243044; }
    * { box-sizing:border-box; font-family:-apple-system,BlinkMacSystemFont,sans-serif; -webkit-tap-highlight-color:transparent; }
    body { margin:0; background:var(--bg); color:var(--text); padding:16px 14px 56px; }
    header { display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px; }
    h1 { font-size:18px; margin:0; }
    button { background:var(--accent); color:#fff; border:0; border-radius:10px; padding:11px 14px; font-weight:600; cursor:pointer; touch-action:manipulation; }
    button.secondary { background:#1e293b; color:var(--text); border:1px solid var(--border); padding:8px 11px; font-size:12px; }
    .panel { background:var(--card); border:1px solid var(--border); border-radius:14px; padding:12px; margin-bottom:12px; }
    input, select, textarea { width:100%; background:#0c111a; color:var(--text); border:1px solid var(--border); border-radius:10px; padding:11px; font-size:15px; }
    textarea { min-height:96px; resize:vertical; margin-bottom:10px; }
    .row { margin-bottom:8px; }
    .models { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:10px; }
    .chip { font-size:12px; padding:7px 11px; border-radius:999px; border:1px solid var(--border); background:#0c111a; color:var(--muted); }
    .chip.active { background:#1b315c; color:#fff; border-color:var(--accent); }
    .status { font-size:12px; color:var(--muted); background:#0e1522; border:1px solid var(--border); border-radius:10px; padding:8px 10px; margin-bottom:12px; word-break:break-word; }
    .grid { display:grid; gap:10px; }
    .card { background:var(--card); border:1px solid var(--border); border-radius:14px; padding:12px; }
    .meta { display:flex; justify-content:space-between; font-size:12px; color:var(--muted); margin-bottom:6px; }
    .content { white-space:pre-wrap; font-size:14px; line-height:1.45; }
    .err { color:#ff7b7b; }
    .hidden { display:none; }
  </style>
</head>
<body>
  <header>
    <h1>AI Hub v2</h1>
    <div style="display:flex;gap:6px;">
      <button type="button" class="secondary" id="settingsBtn">Settings</button>
      <button type="button" class="secondary" id="lockBtn">Lock</button>
    </div>
  </header>

  <div id="statusBar" class="status">Ready</div>

  <section id="settingsPanel" class="panel hidden">
    <div class="row">
      <select id="modeSelect">
        <option value="worker">Worker Proxy (URL + Hub Passkey)</option>
        <option value="direct">Direct OpenRouter (Client API Key)</option>
      </select>
    </div>
    <div id="workerFields">
      <div class="row"><input id="workerUrl" placeholder="https://your-worker.workers.dev" /></div>
      <div class="row"><input id="hubKey" type="password" placeholder="Hub Passkey" /></div>
    </div>
    <div id="directFields" class="hidden">
      <div class="row"><input id="directKey" type="password" placeholder="sk-or-v1-..." /></div>
    </div>
    <button type="button" id="saveBtn">Save to This Safari</button>
  </section>

  <section class="panel">
    <div class="models" id="chips"></div>
    <textarea id="prompt" placeholder="Ask all selected AIs at once..."></textarea>
    <button type="button" id="sendBtn" style="width:100%;">Send to Selected AIs</button>
  </section>

  <section id="results" class="grid"></section>

  <script>
    (function () {
      const statusBar = document.getElementById("statusBar");
      const setStatus = (msg) => { statusBar.textContent = msg; };

      window.addEventListener("error", (e) => {
        setStatus("JS Error: " + (e.message || "unknown"));
      });

      const MODELS = [
        "openai/gpt-4o-mini",
        "google/gemini-2.5-flash",
        "anthropic/claude-sonnet-4.6",
        "deepseek/deepseek-chat",
        "x-ai/grok-3-mini",
        "perplexity/sonar"
      ];
      const selected = new Set(MODELS.slice(0, 4));

      const chipsEl = document.getElementById("chips");
      MODELS.forEach((m) => {
        const b = document.createElement("button");
        b.type = "button";
        b.className = "chip" + (selected.has(m) ? " active" : "");
        b.textContent = m.split("/")[0];
        b.addEventListener("click", () => {
          if (selected.has(m)) selected.delete(m);
          else selected.add(m);
          b.classList.toggle("active");
          setStatus("Selected: " + Array.from(selected).map(x => x.split("/")[0]).join(", "));
        });
        chipsEl.appendChild(b);
      });

      const panel = document.getElementById("settingsPanel");
      const modeSelect = document.getElementById("modeSelect");
      const workerFields = document.getElementById("workerFields");
      const directFields = document.getElementById("directFields");

      function syncMode() {
        const isDirect = modeSelect.value === "direct";
        workerFields.classList.toggle("hidden", isDirect);
        directFields.classList.toggle("hidden", !isDirect);
      }

      function openSettings(forceOpen) {
        const shouldOpen = typeof forceOpen === "boolean" ? forceOpen : panel.classList.contains("hidden");
        panel.classList.toggle("hidden", !shouldOpen);
        if (shouldOpen) {
          modeSelect.value = localStorage.getItem("hub_mode") || "worker";
          document.getElementById("workerUrl").value = localStorage.getItem("hub_url") || "";
          document.getElementById("hubKey").value = localStorage.getItem("hub_key") || "";
          document.getElementById("directKey").value = localStorage.getItem("hub_or_key") || "";
          syncMode();
          setStatus("Settings open");
        }
      }

      document.getElementById("settingsBtn").addEventListener("click", () => openSettings());
      modeSelect.addEventListener("change", syncMode);

      document.getElementById("saveBtn").addEventListener("click", () => {
        localStorage.setItem("hub_mode", modeSelect.value);
        localStorage.setItem("hub_url", document.getElementById("workerUrl").value.trim().replace(/\/+$/, ""));
        localStorage.setItem("hub_key", document.getElementById("hubKey").value.trim());
        localStorage.setItem("hub_or_key", document.getElementById("directKey").value.trim());
        panel.classList.add("hidden");
        setStatus("Saved locally in Safari");
      });

      document.getElementById("lockBtn").addEventListener("click", () => {
        localStorage.removeItem("hub_key");
        localStorage.removeItem("hub_or_key");
        setStatus("Locked — credentials cleared");
      });

      function esc(s) {
        return String(s || "").replace(/[&<>"']/g, (c) => ({
          "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
        }[c]));
      }

      async function callDirect(model, prompt, apiKey) {
        const t0 = Date.now();
        try {
          const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
            method: "POST",
            headers: {
              "Authorization": "Bearer " + apiKey,
              "Content-Type": "application/json",
              "HTTP-Referer": location.origin,
              "X-OpenRouter-Title": "Personal AI Hub"
            },
            body: JSON.stringify({ model, messages: [{ role: "user", content: prompt }] })
          });
          const data = await res.json();
          if (!res.ok) return { model, ok: false, latencyMs: Date.now() - t0, error: data?.error?.message || ("HTTP " + res.status) };
          return { model, ok: true, latencyMs: Date.now() - t0, text: data?.choices?.[0]?.message?.content || "" };
        } catch (e) {
          return { model, ok: false, latencyMs: Date.now() - t0, error: e.message || "Network error" };
        }
      }

      document.getElementById("sendBtn").addEventListener("click", async () => {
        const prompt = document.getElementById("prompt").value.trim();
        const models = Array.from(selected);
        const resultsEl = document.getElementById("results");
        if (!prompt) return setStatus("Enter a prompt first");
        if (!models.length) return setStatus("Select at least one model");

        const mode = localStorage.getItem("hub_mode") || "worker";
        const btn = document.getElementById("sendBtn");
        btn.disabled = true;
        setStatus("Querying " + models.length + " models...");
        resultsEl.innerHTML = '<div class="card"><div class="content">Working...</div></div>';

        try {
          let results;
          if (mode === "direct") {
            const apiKey = localStorage.getItem("hub_or_key");
            if (!apiKey) { openSettings(true); throw new Error("Add OpenRouter key in Settings"); }
            results = await Promise.all(models.map((m) => callDirect(m, prompt, apiKey)));
          } else {
            const url = localStorage.getItem("hub_url");
            const key = localStorage.getItem("hub_key");
            if (!url || !key) { openSettings(true); throw new Error("Add Worker URL and Hub Passkey in Settings"); }
            const res = await fetch(url, {
              method: "POST",
              headers: { "Content-Type": "application/json", "X-Hub-Key": key },
              body: JSON.stringify({ prompt, models })
            });
            const data = await res.json();
            if (!res.ok) throw new Error(data.error || ("HTTP " + res.status));
            results = data.results || [];
          }

          resultsEl.innerHTML = results.map((r) => `
            <div class="card">
              <div class="meta"><strong>${esc(r.model)}</strong><span>${r.latencyMs ?? ""} ms</span></div>
              <div class="content ${r.ok ? "" : "err"}">${esc(r.ok ? r.text : r.error)}</div>
            </div>
          `).join("");
          setStatus("Done (" + results.length + " responses)");
        } catch (e) {
          resultsEl.innerHTML = `<div class="card"><div class="content err">${esc(e.message)}</div></div>`;
          setStatus("Error: " + e.message);
        } finally {
          btn.disabled = false;
        }
      });

      const mode = localStorage.getItem("hub_mode") || "worker";
      const ready = mode === "direct"
        ? !!localStorage.getItem("hub_or_key")
        : (!!localStorage.getItem("hub_url") && !!localStorage.getItem("hub_key"));
      if (!ready) openSettings(true);
    })();
  </script>
</body>
</html>
