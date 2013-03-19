ODT

[x] controllare il codice e il nome del plugin nel pom del plugin di riferimento CORREGGERE i riferimenti con questa stringa:


    The purpose of this guide is to provide a complete description of the Action Logger
    Plugin whose code is XXXX-YYYY-ZZZZ (simply ZZZZ throughout this guide) for the Entando
    platform.


[x] sostituire occorrenze di Framework con Platform quando ci si riferisce ad Entando
[x] ant-contrib non è opzionale
[x] invertire le procedure di installazione (prima DEVELOPMENT poi PRODUCTION)
[x] Aggiungere ${entando.version} al posto della versione nella modifica del pom.xml
[x] rigenerare l'indice
[x] worth noting AL POSTO DI noticing
[x] allineare versione PDF
[x] le liste puntate iniziano con la minuscola


Wiki aziendale 3.0:

[x] sostituire la parola document con guide se il documento è per il wiki online
[x] rigenerare il l'indice


Per la 3.2

Documentazione generale

wiki:
[ ] >WARNING: this guide is currently under revision for the release of Entando 3.2


Plugin

[ ] >WARNING: this guide is currently under revision for the release of Entando 3.2
[ ] Levare il rif artefatto "zip" dalle istruzioni di installazione (pom.xml)
[ ] Levare il rif artefatto "zip" dalle istruzioni di installazione (pacchetti maven central)
[ ] cambiare la dicitura degli artifatti necessari E aggiornare i riferimenti ai WAR

  To install XXXX in a production environment the file XXXXX.war is needed; we will refer to this file as WAR package.

[ ] levare il riferimento al db nella procedura di installazione in produzione

[ ] cambiare con questa frase prima dell'artefatto da aggiunger nel pom

  Open the `pom.xml` of your project: locate the `<dependencies>` tag toward the end of the file, after the `<build>` tag; if the tag dependencies doesn't exist just create a new one just after the closure of build.

Add the following snippet inside the dependencies:

[ ] aggiungere alla fine dell'installazione nell'ambiente di produzione la dicitura

	Now the servlet container can be restarted.

[ ] levare tutta la parte relativa al setup del db



TODO:
  MD: sostituire i nomi dei plugin con i link
      Note: -->   ">"
  ODT: sostituire i riferimenti ai plugin con i nomi completi entando-plugin-XXXXX
       ' let '
  controllare la procedura di installazione
  controllare che il la dicitura developer's guide sia ancora in vigore

