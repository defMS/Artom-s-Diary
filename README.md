# <h1>Progetto di Codifica di testi 22/23 </h1>
Il progetto è stato realizzato da Matteo Solini per il corso di <b>Codifica di testi</b> del professor Angelo Mario Del Grosso, nell'anno accademico 2022-2023, all'interno del CdL di <b>Informatica Umanistica</b>.
### <h2>Comando per la validazione XML tramite Xerces</h2>
java -cp "Xerces-J-bin.2.12.1/xerces-2_12_1/xml-apis.jar;Xerces-J-bin.2.12.1/xerces-2_12_1/xercesImpl.jar;Xerces-J-bin.2.12.1/xerces-2_12_1/xercesSamples.jar" dom.Counter -v diario.xml

### <h2>Comando per la generazione del documento HTML di output tramite il processore XSLT Saxon </h2>
java -jar ./SaxonHE10-3J/saxon-he-10.3.jar -s:diario.xml -xsl:progetto.xsl -o:risposta.html

To get the program running, the two Xerces folders must be unzipped.

[Guarda il sito](https://defms.github.io/Artom-s-Diary/)
