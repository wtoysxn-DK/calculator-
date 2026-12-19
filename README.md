<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  .calc{max-width:300px;margin:20px auto;font-family:sans-serif}
  #out{background:#222;color:#fff;font-size:32px;padding:16px;text-align:right;border-radius:8px}
  .keys{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:8px}
  button{font-size:22px;height:56px;border:0;border-radius:8px}
</style>
</head>
<body>
<div class="calc">
  <div id="out">0</div>
  <div class="keys" id="keys"></div>
</div>
<script>
  var out = document.getElementById("out");
  var keys = ["7","8","9","/","4","5","6","*","1","2","3","-","0",".","C","+","="];
  var expr = "";

  keys.forEach(function(k){
    var b = document.createElement("button");
    b.textContent = k;
    b.onclick = function(){ press(k); };
    document.getElementById("keys").appendChild(b);
  });

  function press(k){
    if(k === "C"){ expr = ""; out.textContent = "0"; return; }
    if(k === "="){
      try { expr = String(eval(expr)); } catch(e){ expr = ""; out.textContent = "Error"; return; }
      out.textContent = expr; return;
    }
    expr += k;
    out.textContent = expr;
  }
</script>
</body>
</html>
