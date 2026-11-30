[index.html](https://github.com/user-attachments/files/35614406/index.html)
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#111827">
  <title>House of Games — Connected Game</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root{color-scheme:dark;--bg:#101522;--panel:#1b2435;--panel2:#222e43;--ink:#f4f6fb;--muted:#aab5c8;--gold:#f4c65e;--blue:#83b9ff;--red:#ff8585;--green:#79d6a4}
    *{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at top,#26334c 0,#101522 55%);color:var(--ink);font:16px/1.5 system-ui,-apple-system,Segoe UI,sans-serif;min-height:100vh}
    main{max-width:1000px;margin:auto;padding:28px 18px 60px}.brand{font-size:13px;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);font-weight:800}
    h1{font-size:clamp(30px,5vw,48px);line-height:1.05;margin:10px 0 8px}h2{margin:0 0 12px;font-size:23px}p{color:var(--muted)}
    .panel{background:linear-gradient(145deg,var(--panel),#172031);border:1px solid #344158;border-radius:18px;padding:22px;margin:18px 0;box-shadow:0 14px 36px #0003}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}.field{display:grid;gap:6px;margin:12px 0}
    label{font-size:13px;color:var(--muted);font-weight:700}input,select{width:100%;padding:13px 14px;border:1px solid #46546d;border-radius:10px;background:#111a29;color:var(--ink);font:inherit}
    button{border:0;border-radius:10px;background:var(--gold);color:#171717;padding:12px 17px;font:700 15px system-ui;cursor:pointer}
    button.secondary{background:#34445f;color:var(--ink)}button.danger{background:#6b3039;color:#fff}button:disabled{opacity:.45;cursor:not-allowed}
    .row{display:flex;gap:10px;align-items:center;flex-wrap:wrap}.hidden{display:none!important}.muted{color:var(--muted)}.code{font:800 clamp(28px,6vw,44px)/1.2 ui-monospace,monospace;letter-spacing:.16em;color:var(--gold)}
    .status{padding:10px 13px;background:#121c2b;border-radius:10px;color:var(--muted);white-space:pre-wrap}.pill{display:inline-block;padding:4px 9px;border-radius:999px;background:#30415c;color:#dce8fb;font-size:12px;font-weight:800;text-transform:uppercase}
    .scores{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.score{background:var(--panel2);border-radius:12px;padding:13px}.score strong{display:block;font-size:26px;color:var(--gold)}
    .question{font-size:clamp(22px,4vw,34px);font-weight:750;min-height:55px}.small{font-size:13px}.error{color:var(--red)}.success{color:var(--green)}
    footer{margin-top:28px;color:#8390a5;font-size:12px}
  </style>
</head>
<body>
<main>
  <div class="brand">A living-room quiz night</div>
  <h1>House of Games</h1>
  <p>A host-led quiz for four contestants and one shared TV screen.</p>

  <section id="connect" class="panel">
    <h2>Connect to a game</h2>
    <div class="grid">
      <div>
        <h3>Host a new game</h3>
        <div class="field"><label for="hostName">Host display name</label><input id="hostName" maxlength="40" value="Host"></div>
        <button id="createBtn">Create game room</button>
      </div>
      <div>
        <h3>Join an existing game</h3>
        <div class="field"><label for="roomCode">Six-character room code</label><input id="roomCode" maxlength="6" autocomplete="off" placeholder="ABC234"></div>
        <div class="field"><label for="displayName">Your display name</label><input id="displayName" maxlength="40" placeholder="Your name"></div>
        <div class="field"><label for="joinRole">Join as</label><select id="joinRole"><option value="contestant">Contestant</option><option value="tv">TV display</option></select></div>
        <button id="joinBtn">Join game</button>
      </div>
    </div>
    <p class="small">Each device/browser should join separately. Contestant seats are allocated in order, up to four.</p>
  </section>

  <section id="game" class="hidden">
    <div class="panel">
      <div class="row" style="justify-content:space-between">
        <div><span class="pill" id="rolePill">ROLE</span><span class="muted small" id="connectionLabel"> Connecting…</span></div>
        <button class="secondary" id="leaveBtn">Leave this screen</button>
      </div>
      <div class="code" id="roomCodeDisplay">------</div>
      <div class="muted small">Share this code with contestants and the TV display.</div>
      <div id="roleDetails" class="muted" style="margin-top:12px"></div>
    </div>

    <div class="panel">
      <div class="row" style="justify-content:space-between"><h2>Live game board</h2><span class="pill" id="gameStatus">LOBBY</span></div>
      <div class="scores" id="scoreBoard"></div>
      <div class="panel" style="background:#111a29;margin-bottom:0">
        <div class="muted small" id="roundLabel">Waiting for the host</div>
        <div class="question" id="questionText">Welcome! The game will appear here.</div>
        <div id="buzzerStatus" class="muted"></div>
      </div>
    </div>

    <section id="hostControls" class="panel hidden">
      <h2>Host controls</h2>
      <p>Only the host can change the shared game state. These controls are the Milestone 1 connectivity controls; full round gameplay arrives in later milestones.</p>
      <div class="field"><label for="roundSelect">Select a round</label><select id="roundSelect">
        <option value="">Choose a round…</option>
        <option>Answer Smash</option><option>Emoji Films &amp; TV</option><option>Missing Vowels</option>
        <option>Higher or Lower</option><option>Connections</option><option>Where Is Kazakhstan?</option><option>Distinctly Average</option>
      </select></div>
      <div class="field"><label for="hostQuestion">Question / TV prompt</label><input id="hostQuestion" maxlength="500" placeholder="Enter a prompt for the TV display"></div>
      <div class="row">
        <button id="publishBtn">Publish to TV</button>
        <button id="buzzerBtn" class="secondary">Open buzzer</button>
        <button id="closeBuzzerBtn" class="secondary">Close buzzer</button>
      </div>
      <div id="hostNotice" class="status" style="margin-top:12px">Host controls ready.</div>
      <h3 style="margin-top:22px">Contestants in this room</h3>
      <div id="membersList" class="muted">Loading…</div>
    </section>

    <section id="contestantControls" class="panel hidden">
      <h2>Your contestant controls</h2>
      <p id="seatLabel">You are connected as a contestant.</p>
      <button id="buzzBtn">BUZZ IN</button>
      <div class="field"><label for="answerInput">Submit an answer (private to host)</label><input id="answerInput" maxlength="300" placeholder="Type your answer"></div>
      <button id="answerBtn" class="secondary">Submit answer</button>
      <div id="contestantNotice" class="status" style="margin-top:12px">Your actions are sent securely to the game.</div>
    </section>
  </section>
  <div id="message" class="status" role="status" aria-live="polite">Connecting to Supabase is not configured until you add your project settings below.</div>
  <footer>Independent fan-made quiz-night software. Not affiliated with or endorsed by the BBC.</footer>
</main>
<script>
(() => {
  // These are the only project-specific browser settings required.
  const SUPABASE_URL = "https://ppmkpcofwqpmljccpvzlvz.supabase.co";
  const SUPABASE_ANON_KEY = "sb_publishable__HXcwg--RXpdq5guHeZUgg_pzvMVfMM";

  const $ = id => document.getElementById(id);
  const showMessage = (message, kind="") => { $("message").textContent = message; $("message").className = "status " + kind; };
  const safe = value => String(value ?? "").replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  let client, roomId=null, roomCode=null, role=null, seat=null, channel=null, stateChannel=null, currentUser=null, reconnecting=false;

  function configured() {
    return SUPABASE_URL.startsWith("https://") && SUPABASE_URL.endsWith(".supabase.co") &&
      !SUPABASE_URL.includes("PASTE_") && SUPABASE_ANON_KEY.startsWith("sb_publishable_") &&
      !SUPABASE_ANON_KEY.includes("PASTE_");
  }
  async function ensureSession() {
    const {data:{session},error:sessionError}=await client.auth.getSession();
    if(sessionError) throw sessionError;
    if(session?.user){currentUser=session.user;return;}
    const {data,error}=await client.auth.signInAnonymously();
    if(error) throw error;
    currentUser=data.user;
  }
  async function rpc(name,args={}) {
    const {data,error}=await client.rpc(name,args);
    if(error) throw error;
    return data;
  }
  function setConnected(label, ok=true){$("connectionLabel").textContent=label;$("connectionLabel").className=ok?"success small":"error small";}
  function render(state) {
    if(!state) return;
    const s=state.public_state || state;
    $("gameStatus").textContent=(s.status||"lobby").toUpperCase();
    $("roundLabel").textContent=s.current_round || "Waiting for the host to select a round";
    $("questionText").textContent=s.question || "Welcome! The game will appear here.";
    $("buzzerStatus").textContent=s.buzzer_open ? (s.buzzed_by ? `Buzzed: ${s.buzzed_by}` : "BUZZER OPEN") : "Buzzer closed";
    const scores=Array.isArray(s.scores)?s.scores:[];
    $("scoreBoard").innerHTML=[0,1,2,3].map(i=>{
      const item=scores[i]||{};
      return `<div class="score"><span>${safe(item.name||`Contestant ${i+1}`)}</span><strong>${Number(item.score||0)}</strong><span class="small muted">Seat ${i+1}</span></div>`;
    }).join("");
  }
  async function refreshMembers() {
    if(role!=="host") return;
    try {
      const members=await rpc("host_list_members",{p_room_id:roomId});
      $("membersList").innerHTML=members.map(m=>`<div>${safe(m.display_name)} — ${safe(m.role)}${m.seat_number?` (seat ${m.seat_number})`:""}</div>`).join("") || "No contestants have joined yet.";
    } catch(e){$("membersList").textContent=e.message;}
  }
  async function subscribe() {
    if(channel) await client.removeChannel(channel);
    channel=client.channel("game-"+roomId)
      .on("postgres_changes",{event:"UPDATE",schema:"public",table:"game_state",filter:"room_id=eq."+roomId},payload=>{
        render(payload.new);
      }).subscribe(status=>{
        if(status==="SUBSCRIBED") setConnected("Live updates connected");
        else if(status==="CHANNEL_ERROR"||status==="TIMED_OUT") setConnected("Live connection interrupted — retrying",false);
      });
    const initial=await rpc("get_game_state",{p_room_id:roomId});
    render(initial);
    if(role==="host") await refreshMembers();
  }
  function enterGame(result, selectedRole) {
    roomId=result.room_id; roomCode=result.room_code || $("roomCode").value.trim().toUpperCase();
    role=selectedRole; seat=result.seat_number||null;
    $("connect").classList.add("hidden");$("game").classList.remove("hidden");
    $("rolePill").textContent=role;$("roomCodeDisplay").textContent=roomCode||"TV DISPLAY";
    $("roleDetails").textContent=role==="host"?"You control the game. Keep this browser session private.":role==="tv"?"This screen is read-only and displays the shared game.":`You are ${result.display_name||"a contestant"} in seat ${seat}.`;
    $("hostControls").classList.toggle("hidden",role!=="host");
    $("contestantControls").classList.toggle("hidden",role!=="contestant");
    if(role==="contestant") $("seatLabel").textContent=`You are ${result.display_name} — contestant seat ${seat}.`;
    subscribe().catch(e=>showMessage("Could not load game state: "+e.message,"error"));
  }
  async function createRoom() {
    try {
      $("createBtn").disabled=true;showMessage("Creating your room…");
      await ensureSession();
      const result=await rpc("create_game_room",{p_host_name:$("hostName").value.trim()||"Host"});
      enterGame(result,"host");showMessage("Room created. Share the six-character code with the other devices.","success");
    } catch(e){showMessage("Could not create room: "+e.message,"error");}
    finally{$("createBtn").disabled=false;}
  }
  async function joinRoom() {
    try {
      $("joinBtn").disabled=true;showMessage("Joining room…");
      await ensureSession();
      const code=$("roomCode").value.trim().toUpperCase();
      const name=$("displayName").value.trim();
      if(!/^[23456789ABCDEFGHJKLMNPQRSTUVWXYZ]{6}$/.test(code)) throw new Error("Enter a valid six-character room code.");
      if(!name) throw new Error("Enter a display name.");
      const selectedRole=$("joinRole").value;
      const result=await rpc("join_game_room",{p_room_code:code,p_display_name:name,p_requested_role:selectedRole});
      enterGame(result,selectedRole);showMessage("Joined successfully. This screen will update as the game changes.","success");
    } catch(e){showMessage("Could not join room: "+e.message,"error");}
    finally{$("joinBtn").disabled=false;}
  }
  async function hostPublish() {
    try {
      const round=$("roundSelect").value, question=$("hostQuestion").value.trim();
      if(!round) throw new Error("Choose a round first.");
      const current=await rpc("get_game_state",{p_room_id:roomId});
      const old=current.public_state||{};
      const next={...old,status:"playing",current_round:round,question,buzzer_open:false,buzzed_by:null};
      await rpc("host_update_game_state",{p_room_id:roomId,p_public_state:next});
      $("hostNotice").textContent="Published. The TV and contestant screens will receive the update.";
    } catch(e){$("hostNotice").textContent=e.message;}
  }
  async function hostBuzzer(open) {
    try {
      const current=await rpc("get_game_state",{p_room_id:roomId}), old=current.public_state||{};
      await rpc("host_update_game_state",{p_room_id:roomId,p_public_state:{...old,buzzer_open:open,buzzed_by:open?null:old.buzzed_by}});
      $("hostNotice").textContent=open?"Buzzer opened.":"Buzzer closed.";
    } catch(e){$("hostNotice").textContent=e.message;}
  }
  async function contestantBuzz() {
    try {const result=await rpc("contestant_buzz",{p_room_id:roomId});$("contestantNotice").textContent=result.message||"Buzz received.";}
    catch(e){$("contestantNotice").textContent=e.message;}
  }
  async function contestantAnswer() {
    try {
      const answer=$("answerInput").value.trim();if(!answer) throw new Error("Type an answer first.");
      await rpc("contestant_submit_answer",{p_room_id:roomId,p_answer:answer});
      $("answerInput").value="";$("contestantNotice").textContent="Answer sent privately to the host.";
    } catch(e){$("contestantNotice").textContent=e.message;}
  }
  async function leave() {
    if(channel){await client.removeChannel(channel);channel=null;}
    roomId=null;roomCode=null;role=null;seat=null;
    $("game").classList.add("hidden");$("connect").classList.remove("hidden");
    showMessage("You have left this screen. Your authenticated session remains in this browser.");
  }
  $("createBtn").addEventListener("click",createRoom);$("joinBtn").addEventListener("click",joinRoom);
  $("publishBtn").addEventListener("click",hostPublish);
  $("buzzerBtn").addEventListener("click",()=>hostBuzzer(true));$("closeBuzzerBtn").addEventListener("click",()=>hostBuzzer(false));
  $("buzzBtn").addEventListener("click",contestantBuzz);$("answerBtn").addEventListener("click",contestantAnswer);
  $("leaveBtn").addEventListener("click",leave);
  if(!configured()){
    showMessage("Setup required: open index.html and replace SUPABASE_URL and SUPABASE_ANON_KEY with your Supabase project URL and publishable key.");
  } else {
    client=window.supabase.createClient(SUPABASE_URL,SUPABASE_ANON_KEY,{auth:{persistSession:true,autoRefreshToken:true,detectSessionInUrl:true}});
    showMessage("Supabase settings detected. Sign in anonymously when you create or join a room.");
    client.auth.onAuthStateChange((event,session)=>{
      if(event==="SIGNED_OUT") setConnected("Signed out",false);
    });
  }
})();
</script>
</body>
</html>
