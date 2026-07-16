<html><head></head><body><h1>Esquema de Ligação — Botões</h1>
<h2>Pinos</h2>

Botão | Pino Arduino
-- | --
Time 1 | 7
Time 2 | 8
Reset | 2


<h2>Como montar</h2>
<p>Cada botão vai entre o pino digital correspondente e o GND. Se estiver usando resistor de pull-up interno (<code>INPUT_PULLUP</code> no código), não precisa de resistor externo — só ligar o botão direto do pino ao GND.</p>
<p>Ordem sugerida:</p>
<ol>
<li>Monte tudo na protoboard antes de qualquer solda.</li>
<li>Ligue um fio de cada botão ao pino indicado na tabela.</li>
<li>Ligue o outro terminal de cada botão ao GND.</li>
<li>Etiquete os fios (Time 1, Time 2, Reset) pra não trocar na hora de testar.</li>
<li>Confira as ligações antes de energizar o Arduino.</li>
</ol>
<p>Com isso conectado, o código já deve reconhecer os três botões sem problema.</p></body></html>