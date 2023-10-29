<p>Uma lista encadeada ou lista ligada &eacute; uma <a href="https://pt.wikipedia.org/wiki/Estrutura_de_dados">estrutura de dados</a> linear e din&acirc;mica. Ela &eacute; composta por v&aacute;rios elementos que est&atilde;o interligados atrav&eacute;s de <a href="https://pt.wikipedia.org/wiki/Ponteiro_(programa%C3%A7%C3%A3o)">ponteiros</a>, ou seja, cada elemento da lista possui um ponteiro que aponta para o <a href="https://pt.wikipedia.org/wiki/Endere%C3%A7o_(mem%C3%B3ria)">endere&ccedil;o de mem&oacute;ria</a> da pr&oacute;xima c&eacute;lula. Desse modo, os elementos da lista n&atilde;o precisam estar em posi&ccedil;&otilde;es cont&iacute;guas da mem&oacute;ria. Isso faz com que a estrutura se torne din&acirc;mica, pois a qualquer momento, &eacute; poss&iacute;vel incluir uma novo elemento na lista, bastando ajustar os ponteiros das c&eacute;lulas j&aacute; existentes, de modo que a nova c&eacute;lula seja inserida na estrutura com &ecirc;xito, na posi&ccedil;&atilde;o desejada pelo programador.</p>
<p>Voc&ecirc; pode declarar listas usando a seguinte sintaxe:</p>
<pre>
A B&iacute;blia &eacute; uma lista com uns versos.
Um verso &eacute; uma lista com uma string.
</pre>

<p>O compilador ir&aacute;, internamente, converter as declara&ccedil;&otilde;es acima, no c&oacute;digo abaixo:</p>

<pre>
Um verso &eacute; um ponteiro para uma estrutura de versos.

Uma estrutura de versos &eacute; uma estrutura com
  Um pr&oacute;ximo verso,
  Um verso anterior e
  Uma string.

Uns versos s&atilde;o uma lista com
  Um primeiro verso e
  Um &uacute;ltimo verso.
</pre>
<p>Na Biblioteca padr&atilde;o existem rotinas diversas para trabalhar com listas.</p>
<p>Exemplos:</p>

<pre>
ACRESCENTE uma lista para umas listas.
ACRESCENTE umas listas para umas outras listas.
INSIRA uma lista em umas listas AP&Oacute;S uma outra lista.
INSIRA umas listas em umas outras listas AP&Oacute;S uma lista.
INSIRA uma lista em umas listas ANTES DE uma outra lista.
INSIRA umas listas em umas outras listas ANTES DE uma lista.
MOVA uma lista de umas listas para outras listas.
MOVA umas listas para umas outras listas.
ANTEPONHA uma lista para umas listas.
ANTEPONHA umas listas para umas outras listas.
REVERTA umas listas.
REMOVA uma lista desde umas listas.
</pre>

<p>Exemplo de utiliza&ccedil;&atilde;o:</p>
<p><code>Acrescente o verso para os versos.</code></p>
<p><code>Insira o verso ap&oacute;s os outros versos.</code></p>
<p><code>Remova o verso desde os versos.</code></p>
<p>A Biblioteca padr&atilde;o tamb&eacute;m aceita o comando</p>
<p><code>"Atribua a quantidade de elementos de uma lista para uma contagem."</code></p>

<p>As listas s&atilde;o alocadas dinamicamente ent&atilde;o &eacute; necess&aacute;rio efetuar a aloca&ccedil;&atilde;o e desaloca&ccedil;&atilde;o de mem&oacute;ria das listas manualmente, de forma expl&iacute;cita.</p>
<p>Exemplos de aloca&ccedil;&atilde;o:</p>
<p><code>Crie a B&iacute;blia.</code></p>
<p><code>Aloque mem&oacute;ria para a B&iacute;blia.</code></p>
<p>Exemplos de desaloca&ccedil;&atilde;o:</p>
<p><code>Destrua a B&iacute;blia.</code></p>
<p><code>Desaloque a B&iacute;blia.</code></p>
<p>Perceba que ao destruir uma lista, todos os seus elementos s&atilde;o destru&iacute;dos juntamente com ela.</p>
<p>Para evitar este comportamento, utilize a palavra-chave "<strong>(refer&ecirc;ncia)"</strong> ap&oacute;s o nome do elemento.</p>
<p>Exemplos:</p>

<pre>
Um campo de estrutura &eacute; uma estrutura com
  Um sinalizador de redirecionamento,
  Um campo (refer&ecirc;ncia),
  Uma rotina de fun&ccedil;&atilde;o (refer&ecirc;ncia),
  Um sinalizador de empilhamento.

Uma unidade sem&acirc;ntica &eacute; uma lista com
  Uma string,
  Um tipo (refer&ecirc;ncia),
  Uma vari&aacute;vel (refer&ecirc;ncia),
  Um tipo atual (refer&ecirc;ncia),
  Um subtexto atual.
</pre>