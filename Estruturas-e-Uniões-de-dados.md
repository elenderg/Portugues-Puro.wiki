<p>Uma <a href="https://en.wikipedia.org/wiki/Record_(computer_science)">estrutura</a> &eacute; um tipo de dado composto, cujo interior abriga uma quantidade qualquer de vari&aacute;veis denominadas "campos" ou "membros".</p>
<p>Exemplo:</p>
<pre>Uma string &eacute; uma estrutura com
  Um caractere inicial e
  Um caractere final.</pre>
<p>Uma estrutura vazia ocupa 0 bits na mem&oacute;ria, mas voc&ecirc; pode definir estruturas de qualquer comprimento adicionando "campos" ou "membros" ao prot&oacute;tipo da estrutura. Esses campos podem ser de qualquer tipo.</p>
<p>O tamanho da estrutura &eacute;, em via de regra, igual &agrave; soma do tamanho de seus campos.</p>
<p>Perceba que a estrutura acima cont&eacute;m 02 membros: o <strong>caractere inicial</strong> e o <strong>caractere final</strong>. isto s&oacute; &eacute; poss&iacute;vel por causa que estes tipos j&aacute; haviam sido declarados previamente (caso contr&aacute;rio o compilador emitiria uma mensagem de erro informando que o tipo de dado declarado n&atilde;o foi reconhecido).</p>
<p>N&atilde;o &eacute; necess&aacute;rio declarar um novo tipo de dado para cada membro de uma estrutura. Se o tipo de dado for utilizado apenas dentro do contexto da estrutura, voc&ecirc; pode utilizar a palavra-chave <strong>"denominado"</strong> (e suas respectivas flex&otilde;es em g&ecirc;nero e n&uacute;mero).</p>
<p>A sintaxe geral &eacute;:</p>
<code>&lt;artigo indefinido&gt; &lt;tipo&gt; denominado &lt;nome&gt;</code>
<p>&nbsp;</p>
<p>Exemplo:</p>
<pre>
Um DEVMODE &eacute; uma estrutura com
\ Cont&eacute;m informa&ccedil;&otilde;es sobre a inicializa&ccedil;&atilde;o de uma impressora ou monitor de v&iacute;deo.
  32 bytes denominados dmDeviceName,
  Uma word denominada dmSpecVersion,
  Uma word denominada dmDriverVersion,
  Uma word denominada dmSize,
  Uma word denominada dmDriverExtra,
  Um n&uacute;mero denominado dmFields,
  Uma word denominada dmOrientation,
  Uma word denominada dmPaperSize,
  Uma word denominada dmPaperLength,
  Uma word denominada dmPaperWidth,
  Uma word denominada dmScale,
  Uma word denominada dmCopies,
  Uma word denominada dmDefaultSource,
  Uma word denominada dmPrintQuality,
  Uma word denominada dmColor,
  Uma word denominada dmDuplex,
  Uma word denominada dmYResolution,
  Uma word denominada dmTTOption,
  Uma word denominada dmCollate,
  32 bytes denominados dmFormName,
  Uma word denominada dmLogPixels,
  Um n&uacute;mero denominado dmBitsPerPel,
  Um n&uacute;mero denominado dmPelsWidth,
  Um n&uacute;mero denominado dmPelsHeight,
  Um n&uacute;mero denominado dmDisplayFlags,
  Um n&uacute;mero denominado dmDisplayFrequency,
  Um n&uacute;mero denominado dmICMMethod,
  Um n&uacute;mero denominado dmICMIntent,
  Um n&uacute;mero denominado dmMediaType,
  Um n&uacute;mero denominado dmDitherType,
  Um n&uacute;mero denominado dmReserved1,
  Um n&uacute;mero denominado dmReserved2.
</pre>
<h1>Uni&otilde;es de dados</h1>
<p>Uma uni&atilde;o &eacute; um valor que pode ter v&aacute;rias representa&ccedil;&otilde;es ou formatos dentro da mesma posi&ccedil;&atilde;o na mem&oacute;ria.</p>
<p>&Eacute; poss&iacute;vel criar uma "<a href="https://en.wikipedia.org/wiki/Union_type">uni&atilde;o</a><a href="https://en.wikipedia.org/wiki/Union_type"> de dados</a>" utilizando a palavra-chave <strong>sob</strong>.</p>
<p>Exemplo:</p>
<pre>
Um n&uacute;mero &eacute; uma estrutura com
  Um primeiro byte,
  Um segundo byte,
  Um terceiro byte,
  Um quarto byte,
  Uma word de ordem inferior sob o primeiro byte,
  Uma word de ordem superior sob o terceiro byte.
  Uma word &eacute; uma estrutura com
  Um byte inicial e
  Um byte final.
</pre>
<p>A estrutura n&uacute;mero, ser&aacute; armazenada da seguinte forma:</p>
<p><img src="https://2907300051-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FW9DLU1YMdC8rZiJDCRdo%2Fuploads%2FZ0aBAV1NIaNApivMAURQ%2Fimage.png?alt=media&amp;token=75c82a08-ff10-4453-bf7c-ebf4fe822c47"/></p>
<p>Conforme a implementa&ccedil;&atilde;o dada acima, cada word ser&aacute; armazenada da seguinte forma:</p>
<p><img src="https://2907300051-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FW9DLU1YMdC8rZiJDCRdo%2Fuploads%2FI83jvmicbdanXcpBBMHe%2Fimage.png?alt=media&amp;token=d946c149-9bbf-481c-a148-ee1c1d87c830"/></p>
<h1>Acessando os valores dos campos de estruturas</h1>
<p>&nbsp;Para obter e modificar algum o valor de algum campo de uma estrutura, utiliza algumas das contra&ccedil;&otilde;es abaixo:</p>
<ul>
<li>
<p><strong>deste</strong></p>
</li>
</ul>
<ul>
<li>
<p><strong>destes</strong></p>
</li>
</ul>
<ul>
<li>
<p><strong>desta</strong></p>
</li>
</ul>
<ul>
<li>
<p><strong>destas</strong></p>
</li>
</ul>
<p>Por exemplo, na estrutura a seguir:</p>
<pre>Uma pessoa &eacute; uma estrutura com
  Um nome,
  Um sobrenome e
  Uma idade.
</pre>
<p>Poder&iacute;amos alterar os valores dos membros individuais desta estrutura da seguinte forma:</p>
<p><code>Atribua "Jo&atilde;o" para o nome desta pessoa.</code></p>
<p><code>Atribua "da Silva" para o sobrenome desta pessoa.</code></p>
<p><code>Atribua 30 para a idade desta pessoa.</code></p>
<p>Ap&oacute;s preencher os campos da estrutura, podemos utilizar da mesma sintaxe para acess&aacute;-los</p>
<p><code>Escreva o nome desta pessoa seguido de " " junto com o sobrenome desta pessoa.</code><p>