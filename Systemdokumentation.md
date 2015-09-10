
#Systemdokumentation PDL-tj?nsten i Regionportalen
*Inneh?ll*

*Systemdokumentation PDL-tj?nsten i Regionportalen
 *Bakgrund och ?ndam?l
 *Funktionsbeskrivning
 *Anv?ndargr?nssnitt
 *?versiktlig systembeskrivning
 *Informations- och verksamhetslogik
 *HSA Medarbetaruppdrag
 *Datalagring
 *Installation
 *Konfiguration
 *Felhantering
  *En k?lla med patientinformation svarar med poster otillr?cklig data
  *En tj?nst med patientinformation ?r ej ?tkomlig
  *En eller flera tj?nster i S?kerhetstj?nsterna svarar ej
  *Tj?nst som ger HSA-medarbetaruppdrag finns ej att tillg?
 *Loggning
 * F?lt som ing?r i loggtj?nsten 
  * UNDERS?KNINGSRESULTAT 
 * Loggtj?nsten i S?kerhetstj?nsterna 
 * Skillnad mellan Loggtj?nst i S?kerhetstj?nsten och i PDL-tj?nstens logg 
 *Lokala utvecklingsmilj?
 *S?kerhet
 *Kvarst?ende utvecklingspunkter

##Bakgrund och ?ndam?l
Patientdatalagen syftar till att reglera hur v?rdpersonal tar del av patientinformation. 

Applikationen "S?k patientinformation med st?d f?r PDL" inneh?ller ett gr?nssnitt som guidar anv?ndaren att g?ra de val som kr?vs f?r att PDL ska uppfyllas. N?r information valts ut s? visas den i en visare som ej ska g?ra annan information tillg?nglig ?n den som anv?ndaren aktivt har valt.

?ndam?let med applikationen ?r fr?mst att skapa en central ing?ng f?r att visa patientinformation och samtidigt f?renkla f?r webbsystem att st?dja PDL.

*Externa resurser*

  * [Socialstyrelsens handbok f?r PDL](http://www.socialstyrelsen.se/regelverk/handbocker/handbokominformationshanteringochjournalforing ). 

##Funktionsbeskrivning
I korthet s? kr?ver PDL att ett antal krav uppfylls innan patientinformation visas.

  1.  V?rdpersonal ska identifieras med stark autentisering (exempelvis SITHS e-legitimation)
  1.  V?rdpersonal ska ha en aktiv patientrelation med patienten
  1.  V?rdpersonal arbetar med ett aktuellt v?rduppdrag som beskriver vad han eller hon f?r tillg?ng att se
  1.  V?rdpersonal kan direkt v?lja bland information som tillh?r den v?rdenhet som uppdraget ligger p?
  1.  V?rdpersonal m?ste aktivt v?lja att f? se information fr?n andra v?rdenheter eller v?rdgivare (om uppdraget till?ter det
  1.  V?rdpersonal m?ste aktivt v?lja vilken information som ?r relevant f?r det aktuella tillf?llet
  1.  Alla val som g?r loggas i en systemlogg och ligger till grund f?r uppf?ljning f?r att st?vja missbruk
  1.  Vid sammanh?llen journalf?ring (direkt?tkomst av information fr?n annan v?rdgivare) s? kr?vs att patienten har gett sitt samtycke till sammanh?llen journalf?ring
  1.  V?rdpersonal som s?kt p? en patient med sp?rrad information p? annan v?rdenhet beh?ver g?ra ett aktivt val att f? se p? vilken v?rdenhet den sp?rrade informationen finns
  1.  V?rdpersonal som vill f? tillg?ng till sp?rrad information p? annan v?rdenhet beh?ver inh?mta samtycke fr?n patient eller intyga att en n?dsituation r?der
  1.  V?rdpersonal kan ej komma ?t sp?rrad information hos andra v?rdgivare utan att f?rst kontakta denna v?rdgivare och be dem att ?ppna sp?rren f?r dem 

##Anv?ndargr?nssnitt
Fl?de v?r V?rdpersonal som vill s?ka p? patientinformation. Detta fl?det visar alla situationer som kan uppst? inom PDL. I normalfallet s? r?cker det med tre musklick.

*Inre sekretess*
  1.  Ett tillg?ngligt medarbetaruppdrag v?ljs och en s?kning g?rs via gr?nssnittet [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_1.png](https)
  1.  Anv?ndaren beh?ver intyga patientrelation om en s?dan inte redan finns [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_2.png](https)
  1.  Anv?ndaren f?r se information som tillh?r v?rdenheten f?r det valda medarbetaruppdraget (i detta fallet tomt). Anv?ndaren v?ljer ist?llet att f? se information fr?n en annan v?rdenhet [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_3.png](https)
  1.  D? det finns sp?rrade v?rdenheter kan anv?ndaren avg?ra om dessa ?r relevant och v?lja att f? se vart informationen finns [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_4.png](https)
  1.  Efter ett aktivt val f?r anv?ndaren se ytterligare tillg?nglig information (uppm?rkt med h?ngl?s)  [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_5.png](https)
  1.  I det fall att anv?ndaren beslutar att den sp?rrade informationen ?r relevant s? kan denne v?lja att passera sp?rren [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_6.png](https)
  1.  Slutgiltligen v?ljer anv?ndaren att g? vidare och visa v?rdsystem [://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_8.png](https)

*Sammanh?llen Journalf?ring*
  1.  Ett tillg?ngligt uppdrag v?ljs och en s?kning g?rs via gr?nssnittet
  1.  Anv?ndaren beh?ver intyga patientrelation om en s?dan inte redan finns
  1.  Anv?ndaren beh?ver intyga att samtyckte fr?n patient finns om en s?dan inte redan finns
  1.  Anv?ndaren f?r se information som tillh?r v?rdenheten f?r det valda medarbetaruppdraget
  1.  Anv?ndaren v?ljer att f? se information fr?n en annan v?rdgivare
  1.  D? det finns sp?rrade v?rdenheter kan anv?ndaren avg?ra om dessa ?r relevant och v?lja att f? se vart informationen finns
  1.  Eftersom uppdraget ?r Sammanh?llen Journalf?ring och informationen finns hos en annan v?rgivare s? kan inte anv?ndaren v?lja att passera sp?rren.
  1.  Slutgiltligen v?ljer anv?ndaren att g? vidare och visa v?rdsystem

##?versiktlig systembeskrivning
Systemet best?r av ett Portlet gr?nssnitt, samt ett antal interna tj?nster som kommunicerar med tredjepartssystem. 

Systemet har ?ven en PostgreSQL-databas i vilken logginformation sparas. Denna kan komma att ers?ttas med en loggtj?nst i framtiden.

Information h?mtas in fr?n flera tj?nster och ger i slut?ndan anv?ndaren m?jlighet att se patientinformation.

[://oppna-program-rp-pdl.googlecode.com/svn/wiki/pdf/PDL%20Informationso%CC%88versikt%20v01.pdf https://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/PDL%20Informationso%CC%88versikt.png](https)
_[://oppna-program-rp-pdl.googlecode.com/svn/wiki/pdf/PDL%20Informationso%CC%88versikt%20v01.pdf Diagram f?r informations?versikt](https)_

##Informations- och verksamhetslogik
Diagrammet beskriver standardfl?det i verksamhetslogiken tillsammans med en beskrivning av hur information transformeras f?r varje steg.

[://oppna-program-rp-pdl.googlecode.com/svn/wiki/pdf/PDL%20Verksamhetslogik%20v02.pdf https://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/PDL%20Verksamhetslogik.png](https)
_[://oppna-program-rp-pdl.googlecode.com/svn/wiki/pdf/PDL%20Verksamhetslogik%20v02.pdf Diagram f?r PDL Verksamhetslogik](https)_

##HSA Medarbetaruppdrag
Diagrammet beskriver logiken f?r att hantera HSA medarbetaruppdrag.

[://oppna-program-rp-pdl.googlecode.com/svn/wiki/pdf/HSA%20Medarbetaruppdrag%20v01.pdf https://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/HSA%20Medarbetaruppdrag.png](https)
_[://oppna-program-rp-pdl.googlecode.com/svn/wiki/pdf/HSA%20Medarbetaruppdrag%20v01.pdf Diagram f?r HSA medarbetaruppdrag](https)_

##Datalagring
Datalagring f?r loggdata sker i tabellen RP_PDL_EVENT_LOG i ett utpekat schema i en SQL-databas (ex PostgreSQL). Se rubriken loggning f?r mer information.  

##Installation
PDL-tj?nsten ?r en Portlet och har beroende mot ett antal andra tj?nster f?r att kunna fungera. Portleten ?r testad i Liferay men har f? direkta beroenden mot Liferay.

Dessa tj?nster kr?vs f?r version 1.0 av PDL-tj?nsten.

|| *Beroende* || *Roll* ||
|| Siteminder || Stark Autentisiering med SITHS Smart card ||
|| HSA Orgmaster || Katalogtj?nst f?r att g?ra uppslag f?r Medarbetaruppdrag, V?rdgivare och V?rdenhet ||
|| Patientrelation (S?K) || En patientrelation mellan anv?ndaren och patienten ?r obligatorisk ||
|| Samtycke till Sammanh?llen Journalf?ring (S?K) || F?r SJF s? kr?vs att patienten gett sitt samtycke  ||
|| Sp?rrar (S?K) || Patienten kan hindra v?rdpersonal att ta del av information om inte en n?dsituation r?der ||
|| K?lldata f?r patientinformation || Olika k?llsystem tillhandah?ller s?kning f?r patientinformation (se separat tabell) ||
|| Visare || Patientinformation kan ha olika visare (see separate table) ||
|| Lagring av logginformation || PostgreSQL databas d?r data ?r persisterad. Kan ?ndras till loggtj?nst i framtiden ||

|| *Source* || *Type of information* || *Viewers* ||
|| Mawell Info Broker || Radiology requests and studies || GE Zero Footprint ||

##Konfiguration
Konfigurationsfiler l?ggs i hemmakatalogen under '~/.rp/pdl'. Exempel p? konfigurationslayout finns i k?llkoden.

Dessa element hanteras i konfigurationsfilerna:
  1.  Certifikat
  1.  Webservice endpoints
  1.  L?senord
  1.  Anslutning till datak?lla

##Felhantering
Eftersom PDL-tj?nsten anv?nds f?r b?de att s?ka upp patientinformation och reglera ?tkomst s? ?r det viktigt att gr?nssnittet hanterar en situation d?r en eller flera underliggande tj?nster inte ?r stabila eller inte svarar. 

Patients?kerhet ?r h?gsta prioritet. D?rf?r f?ruts?tter PDL-tj?nsten att n?r fel uppt?r i underliggande tj?nster s? ska anv?ndaren ?nd? i m?jligaste m?n f? fortsatt ?tkomst till den information som finns tillg?nglig.

Nedan f?ljer ett par exempel p? felhantering i praktiken i PDL-tj?nsten.

###En k?lla med patientinformation svarar med poster otillr?cklig data
K?lldata m?ste vara uppm?rkt med HSA-ID f?r v?rdenhet, om detta ej sker s? visas den information som finns tillg?nglig upp f?r anv?ndaren tillsammans med en information om att ytterligare information som ej visas finns.

###En tj?nst med patientinformation ?r ej ?tkomlig
Om det finns patientinformation tillg?nglig fr?n andra k?llor s? visas denna informationen tillsammans med ett varning om att information ej kunde h?mtas fr?n alla underliggande k?llor.

###En eller flera tj?nster i S?kerhetstj?nsterna svarar ej
Om en eller flera tj?nster i s?kerhetstj?nsterna ej svarar s? passeras dessa. En varning ges om att mer information ?n vanligt kan vara tillg?ngligt

Detta ?r ett exceptionellt l?ge som m?ste ?tg?rdas omg?ende, men informationen ?r fortfarande tillg?nglig:
  1.  Fel i sp?rrtj?nsten - Ingen information ?r blockeras
  1.  Fel i patientrelationstj?nsten - Alla patienter har en giltlig relation
  1.  Fel i samtyckestj?nsten - Alla patienter samtycker till att dela med sig av sin information

###Tj?nst som ger HSA-medarbetaruppdrag finns ej att tillg?
Stark autentisering ?r viktigt, d?rf?r f?r anv?ndaren inte forts?tta i detta fallet.

##Loggning

Loggning ?r en viktig komponent i PDL-tj?nsten f?r att kunna i efterhand granska de val som en anv?ndare gjort i applikationen.

## F?lt som ing?r i loggtj?nsten 

Varje loggpost inneh?ller f?ljande f?lt.

|| *F?ltnamn* || *Beskrivning* || *Exempel* ||
|| id || Unikt id f?r raden || 021b9675-5b12-4f36-81e5-ead005adfd9d ||
|| employee_display_name || Visningsnamn f?r anst?llde || Karin Mattsson ||
|| employee_id || employee_id || SE2321000131-P000000000977 ||
|| patient_display_name || Visningsnamn f?r patient || Tian Testberg ||
|| patient_id || Patient ID (ex personnummer) || 201010101010 ||
|| assignment_display_name || Visningsnamn p? medarbetaruppdrag || VoB SJF_NU Akutklinik ||
|| assignment_id || HSA-ID p? medarbetaruppdrag || SE2321000131-S000000012310 ||
|| care_provider_display_name || Visningsnamn f?r v?rdgivare || V?stra G?talandsregionen ||
|| care_provider_id || HSA-ID p? v?rdgivare || SE2321000131-E000000000001 ||
|| care_unit_display_name || Visningsnamn f?r v?rdenhet || Akutklinik ||
|| care_unit_id || HSA-ID p? v?rdenhet || SE2321000131-E000000006834 ||
|| creation_time || Tid n?r loggen skapades || 2014-03-03 15:11:11.133+01 ||
|| log_text || Text som beskriver vad anv?ndaren s?g i gr?nssnittet || ### UNDERS?KNINGSRESULTAT  <BR>  [   ]  (   )  V?stra G?talandsregionen - Verksamhet Medicin Geriatrik och Akutmottagning ?stra ||
|| system_id || Identifiering p? vilket system som loggat || Regionportalen - S?k Patient PDL ||
|| user_action || Vilket aktiva val som anv?ndaren utf?rt || ATTEST_RELATION ||
|| search_session || Unikt id f?r att knyta ihop de aktiva val som gjorts under en s?kning || "bba806a0-d16c-4d59-9668-cec16f89f7e9" ||

Under en s?kning skapas flera rader av logginformation i databasen. Det som ?r intressant ?r att se vilka aktiva val anv?ndaren g?r. Detta skrivs in i f?ltet user_action ovan.

|| *F?ltv?rde* || *Loggningstillf?lle* ||
|| SEARCH_PATIENT || N?r patienten trycker p? s?kknappen ||
|| ATTEST_RELATION || N?r en patientrelation beh?ver attesteras ||
|| ATTEST_CONSENT || N?r ett patientsamtycke till sammanh?llen jounralf?ring attesteras ||
|| EMERGENCY_CONSENT || N?r en n?dsituation r?der och samtycke till sammanh?llen journalf?ring beh?vs ||
|| REVEAL_BLOCKED || N?r anv?ndaren anser sig beh?va f? reda p? vilken information som ?r skyddad ||
|| PASS_BLOCKED || Passera blockerad information med medgivande fr?n patient ||
|| EMERGENCY_PASS_BLOCKED || Passera blockerad infomrmation vid n?dsituation ||
|| REVEAL_OTHER_UNITS || Visar informationsresurstype fr?n andra v?rdgivare ||
|| REVEAL_OTHER_PROVIDER || Visar informationsresurstype fr?n andra v?rdenheter ||
|| SUMMARY_CARE_SYSTEMS || Visa summeringen f?r v?rdapplikation ||
|| ENTER_CARE_SYSTEM || Vilken v?rdapplikation som anv?ndaren ?ppnar ||

## Loggtj?nsten i S?kerhetstj?nsterna 
Det finns en loggningstj?nst i s?kerhetstj?nsterna, men den var ej klar vi byggandet av PDL-tj?nsten. D?rf?r togs beslutet att bygga en lokal loggtj?nst i PDL-tj?nsterna. Men utg? ifr?n S?kerhetstj?nsternas loggtj?nst f?r att senare kunna byta ?ver.

## Skillnad mellan Loggtj?nst i S?kerhetstj?nsten och i PDL-tj?nstens logg 

|| *F?ltnamn PDL-logg* || *F?ltnamn loggtj?nst i S?kerhetstj?nsterna*  || 
|| id || Log > LogId  ||  
|| employee_display_name || Log > User > Name  ||
|| employee_id || Log > User > UserId  || 
|| patient_display_name || Log > Resources > PatientName  ||
|| patient_id || Log > Resources > PatientId  ||
|| assignment_display_name ||  || 
|| assignment_id || Log > User > Assignment  || 
|| care_provider_display_name || Log > User > CareProvider > CareProviderName  ||
|| care_provider_id || Log > User > CareProvider > CareProviderId  || 
|| care_unit_display_name || Log > User > CareUnit > CareUnitName  ||
|| care_unit_id || Log > User > CareUnit > CareUnitId  || 
|| creation_time || Log > Activity > StartDate  || 
|| log_text || Log > Resources > Resource  || 
|| system_id || Log > System > SystemId  || 
|| user_action || ||
|| search_session || || 

##Lokala utvecklingsmilj?
##S?kerhet
##Kvarst?ende utvecklingspunkter