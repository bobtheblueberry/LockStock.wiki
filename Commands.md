<h1>User Commands</h1>
<pre><strong>/ls ? - help</strong>
List help contents<br/>
<strong>/ls lock </strong>
Locks a container<br/>
<strong>/ls private</strong>
Locks a container<br/>
<strong>/ls public</strong>
Creates a public container that anyone can open<br/>
<strong>/ls encrypt &lt;pass&gt;</strong>
Encrypts container with a password<br/>
<strong>/ls decrypt &lt;pass&gt;</strong>
Decrypts container to access it<br/>
<strong>/ls info</strong>
Displays info on locked block<br/>
<strong>/ls add &lt;player&gt; &lt;access|modify|full&gt;</strong>
Adds player to lock<br/>
<strong>/ls remove</strong>
Removes player from lock<br/>
<strong>/ls limits</strong>
Displays status on player's block limits<br/>
<strong>/ls autolock &lt;on|off|default&gt;</strong>
Sets the option to auto lock. default is the configuration in the plugin's config file<br/>
<strong>/ls mode &lt;single|persistent&gt;</strong>
Use persistent mode to do multiple operations without having to repeat the command<br/>
<strong>/ls escape</strong>
Escapes persistent mode<br/>
</pre>

<h1>Admin commands</h1>
<pre><strong>/ls changeowner &lt;player&gt;</strong>
Changes lock owner to specified player<br/>
<strong>/lsa clearplayer &lt;player&gt; [world]</strong>
Deletes all locks owned by player<br/>
<strong>/lsa updatename &lt;new playername&gt;</strong>
Updates player name to current one from Mojang. Use their new Minecraft name.<br/>
<strong>/lsa importfromsqlite</strong>
Imports from sqlite database<br/>
<strong>/lsa listplayer &lt;player&gt; [world] [|&lt;regex&gt;] [page]</strong>
lists locks by player<br/>
/lsa ? listplayer for help on this command<br/>
</pre>

<h2>listplayer Command</h2>

The listplayer command supports searching in two different ways:
<ul><li>String search</li><li>Regular expression Search</li></ul>
<h3>To use String search, start the keyword with a pipe (|)</h3>
<p>/lsa listplayer Notch |Beacon <br/>Seaches for 'Beacon'</p>

<h3>To use a regular expression, start with |$</h3>
<p>
/lsa listplayer Notch |$.+Public.+
<br/>Searches for Public<br/><br/>
/lsa listplayer Notch |$\(([\w]+:)?-16,-?[0-9]+,-?[0-9]+\)\WPrivate.+
<br/>Searches for Private locks where X = -16

</p>
<br/>