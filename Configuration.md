<h1>Config.yml Setup</h1>
<h2>Database</h2>
<blockquote>
<h3>Default database is Sqlite, but if you prefer MySQL the setup is self-explanatory</h3>
<blockquote>
<p>mysql: true<br>
mysql-hostname: localhost<br>
mysql-port: 3306<br>
mysql-database: minecraft<br>
mysql-user: root<br>
mysql-password: root<br>
mysql-table: lockstock    </p>
</blockquote>
</blockquote>
<br/><br/>
<h2>Some other options</h2>
<blockquote>
<h3>when true, server operators will have all LockStock permissions</h3>
<blockquote>
<p>op-is-admin: true</p>
</blockquote>
<h3>Garbage collection interval in minutes. You probably won't need to change this.</h3>
<blockquote>
<p>garbage-collection: 10</p>
</blockquote>
<h3>Use this to warn players they cannot lock any more blocks</h3>
<blockquote>
<p>autoprotect-warn: true   </p>
</blockquote>
</blockquote>
<br/><br/>
<h2>Disabling LockStock in specific worlds</h2>
<blockquote>
<p>worlds-disabled:<br>
 &nbsp;&nbsp; - creative_world<br>
  &nbsp;&nbsp; - world_of_grief</p>
</blockquote>
<br/><br/>
<h2>Enable locking of specific blocks. You can use numbers too.</h2>
<blockquote>
<p>blocks:<br>
  &nbsp;&nbsp;- chest<br>
 &nbsp;&nbsp; - 146<br>
 &nbsp;&nbsp; - Hopper<br>
&nbsp;&nbsp;  - cake    </p>
</blockquote>
<br/><br/>
<h3>Automatically lock these blocks when they are placed</h3>
<blockquote>
<p>autoprotect:<br>
  &nbsp;&nbsp; - chest<br>
 &nbsp;&nbsp;  - trapped_chest<br>
  &nbsp;&nbsp; - dropper<br>
  &nbsp;&nbsp; - 170    </p>
</blockquote>
<br/><br/>
<h3>Limiting players</h3>
<p><strong>Example 1:</strong><br>
Players in group <code>ServerInfidels</code> shall be allowed 5 chests, 2 beacons, and unlimited everything else    </p>
<blockquote>
<p>groups:<br>
 &nbsp;&nbsp;ServerInfidels:<br>
 &nbsp;&nbsp;&nbsp;&nbsp;default: unlimited<br>
  &nbsp;&nbsp;&nbsp;&nbsp;chest: 5<br>
 &nbsp;&nbsp;&nbsp;&nbsp;beacon: 2     </p>
</blockquote>
<p><strong>Example 2:</strong><br>
Players in group <code>Freemium</code> shall be allowed 10 protections in total.   </p>
<blockquote>
<p>&nbsp;groups:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;Freemium:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;default: 10    </p>
</blockquote>