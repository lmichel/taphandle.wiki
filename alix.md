
# Alix

for this project, the purpose is to connect alix to taphandle and for each table who have position coordonnate in taphandle, give the possibility to show a button who can launch  alix and when  alix is launched, we can use it to get order position of table in taphandle.

1-connect alix to taphandle:  done!

2-show a button who can launch  alix every single  table who have position coordonnate: done!

3-Loading the firt position of every single table who has position coordonnate : done ! 

4-Display the positions of a table containing coordinates taphandle position on alix and at each move on alix, display the new coordinates
the modified file is in **Alix project>webcomponent>demo>alixTproReady.js**: done!
 
To do this, we have used *curl* to verfied and get the correct url by typind in the terminal :
> curl --head -X POST 'http://www.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/tap/sync?RUNID=TapHandle-betacadc;ivoa;ObsCore&PHASE=RUN&REQUEST=doQuery&LANG=ADQL&QUERY=SELECT++TOP+100++*%0AFROM+ivoa.ObsCore%0A'

5- Modified the Alix API file to give the possibility to enter a URL and the name of a table to display on alix the positions of this table. : done !

To do this we created a file alixCACDReady.js in alix and we loaded this file in alixapi.html.



** #  difficulties encountered**

Difficulties to Remouve the button when we want load somme table who doesn't have position coordonnate:  in progress!
Difficulties to display the button only once when loading different tables that have position coordinates: in progress!

Some Bugs have been encountered when loading some tables in tabhandle, especially the XMM ObsCore10 table.
The 64 base is not yet implement in gavo an simbad database so we can't display their position table in alix app.
we have just displaying a message to sho user that the services is not yet implement went cliking on each table.

**# solution found **

Display the button beford the end of  title of every component that have table who has position coordonnate: done!
the modified files are in **taphandle project>webcomponent>javascript>resultpaneView.js**

