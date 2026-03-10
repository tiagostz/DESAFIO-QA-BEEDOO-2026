<h1 align="center">DESAFIO QA - BEEDOO 2026</h1>

<hr>

<h2>2. Exploração da aplicação</h2>

<h3>🎯 Objetivo da aplicação</h3>
<p>
A aplicação tem como objetivo permitir o <strong>gerenciamento de cursos</strong> dentro de uma plataforma,
possibilitando o <strong>cadastro, visualização e exclusão</strong> de cursos disponíveis.
</p>

<h3>🔄 Principais fluxos disponíveis</h3>
<ul>
  <li>Cadastro de cursos;</li>
  <li>Visualização de cursos cadastrados;</li>
  <li>Exclusão de cursos;</li>
</ul>

<h3>⚠️ Pontos críticos para teste</h3>
<ul>
  <li>Validação de campos obrigatórios no cadastro;</li>
  <li>Possibilidade de editar um curso após cadastro;</li>
  <li>Exclusão correta de cursos;</li>
  <li>Exibição correta das informações cadastradas;</li>
  <li>Comportamento do sistema ao inserir dados inválidos;</li>
</ul>

<hr>

<h2>3. Criação de cenários e casos de teste</h2>

<h3>Cenário 1 — Excluir curso da listagem</h3>

<pre>
DADO que o usuário está na página de cursos
E existe um curso cadastrado na lista
QUANDO o usuário clicar no botão "Excluir" do curso
ENTÃO o curso deveria ser removido da listagem
</pre>

<h3>Cenário 2 — Impedir cadastro de curso com campos obrigatórios vazios</h3>

<pre>
DADO que o usuário está na página de cadastro de curso
QUANDO o usuário tentar salvar o curso sem preencher os campos obrigatórios
ENTÃO o sistema deve exibir mensagens de validação
E o cadastro não deve ser realizado
</pre>

<h3>Cenário 3 — Validar campo que aceita apenas números</h3>

<pre>
DADO que o usuário está na página de cadastro de curso
QUANDO o usuário inserir letras em um campo que aceita apenas números
E tentar salvar o cadastro
ENTÃO o sistema deve impedir o salvamento
E exibir uma mensagem de validação informando que o campo aceita apenas números
</pre>

<h3>Cenário 4 — Validar formato de campos de texto</h3>

<pre>
DADO que o usuário está na página de cadastro de curso
QUANDO o usuário inserir apenas números em um campo destinado a texto
E tentar salvar o cadastro
ENTÃO o sistema deve validar o conteúdo inserido
E exibir uma mensagem informando o formato inválido
</pre>

<hr>

<h2>4. Execução dos testes</h2>

<h3>🐞 Bug 1 — Botão de exclusão não remove o curso</h3>

<p><strong>Evidência:</strong> Vídeo 1</p>

<p><strong>Descrição:</strong><br>
Ao clicar no botão de excluir curso, o sistema não remove o curso da listagem.
</p>

<h4>Passos para reproduzir</h4>

<ol>
  <li>Acessar a página de cursos</li>
  <li>Localizar um curso na listagem</li>
  <li>Clicar no botão <strong>Excluir</strong></li>
</ol>

<p><strong>Resultado atual:</strong><br>
O curso permanece na lista e não é removido.
</p>

<p><strong>Resultado esperado:</strong><br>
O sistema deveria remover o curso da listagem após a exclusão.
</p>

<p><strong>Severidade:</strong> 🔴 Alta</p>

<hr>

<h3>🐞 Bug 2 — Sistema permite cadastro com campos vazios e sem validação</h3>

<p><strong>Evidência:</strong> Vídeo 2</p>

<p><strong>Descrição:</strong><br>
O sistema permite cadastrar um curso com campos vazios e também aceita valores inválidos nos campos.
</p>

<h4>Passos para reproduzir</h4>

<ol>
  <li>Acessar a página de cadastro de curso</li>
  <li>Deixar campos obrigatórios vazios</li>
  <li>Inserir apenas números em campos de descrição</li>
  <li>Clicar em <strong>Salvar</strong></li>
</ol>

<p><strong>Resultado atual:</strong><br>
O sistema permite salvar o curso mesmo com campos vazios ou com dados inválidos.
</p>

<p><strong>Resultado esperado:</strong></p>

<ul>
  <li>Impedir cadastro com campos obrigatórios vazios</li>
  <li>Validar o tipo de dado esperado em cada campo</li>
  <li>Exibir mensagens de erro ao usuário</li>
</ul>

<p><strong>Severidade:</strong> 🔴 Alta</p>

<hr>

<h2>📹 Evidências</h2>

<p>
<strong>Vídeo 1 – Teste de exclusão de curso</strong><br>
<a href="https://drive.google.com/file/d/1aLzFuTJnblUxefeukUxQvgobhQErDr1n/view?usp=sharing">
Assistir vídeo
</a>
</p>

<p>
<strong>Vídeo 2 – Teste de validação de campos no cadastro</strong><br>
<a href="https://drive.google.com/file/d/1zZ7BtIny9tY2Pkl9GydQm-GhJX7zwQ0H/view?usp=sharing">
Assistir vídeo
</a>
</p>
