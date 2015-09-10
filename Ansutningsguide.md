
#Anslutningsguide PDL-tj?nsten i Regionportalen
*Inneh?ll*

*Anslutningsguide PDL-tj?nsten i Regionportalen
 *?versikt
 *Tillhandah?lla en s?ktj?nst f?r patientbunden v?rdinformation
  *S?ktj?nst
  *Klassificering av information
 *M?rka upp v?rdinformation med HSA-ID
  *Om HSA fr?n Ineras hemsida
 *Webbaserad visare
 *Mottaga och tolka biljetter
  *PDL-Biljett
  *SAML-biljett

##?versikt
Anslutande v?rdapplikationer beh?ver genomf?ra ett antal aktiviteter f?r att ansluta sig.

F?ljande stycken beskriver i detalj vad som kr?vs.

Av dessa s? ?r uppm?rkning med HSA-ID ?r en aktivitet som beh?ver g?ras vid en anpassning till Patientdatalagen, oavsett om Regionportalens PDL-tj?nst anv?nds eller om en egen anpassning g?rs.

##Tillhandah?lla en s?ktj?nst f?r patientbunden v?rdinformation
F?r att PDL-tj?nsten ska kunna avg?ra om en patient har v?rdinformation knutet till sig s? beh?vs en s?ktj?nst f?r patientinformation och en klassificering av vilken typ av information som finns. 

###S?ktj?nst
S?ktj?nsten ?r en web service som tar emot ett patient-ID, exempelvis ett personnummer. 

Svaret fr?n tj?nsten inneh?ller patientbunden information, d?r viss information ?r obligatorisk.

|| Information || Obligatorisk ||
|| HSA-ID p? enhet som ?ger informationen || JA`*` ||
|| Resurs-ID f?r informationen || JA ||
|| HSA-ID p? _v?rdenhet_ som ?ger informationen || NEJ ||
|| HSA-ID p? v?rdgivare som ?ger informationen || NEJ  ||

`*` = Om HSA-ID p? niv?erna V?rdenhet och V?rdgivare finns s? ers?tter detta HSA-ID p? enhet

Resurs-ID ?r de ID som v?rdapplikationen f?r tillbaka. PDL-tj?nsten skickar en biljett som inneh?ller ett urval av Resurs-ID:n, baserat p? hur anv?ndaren valt information i PDL-tj?nstens gr?nssnitt. 

Formatet p? Resurs-ID best?ms av v?rdapplikationen.

###Klassificering av information

Patientinformationen beh?ver klassificeras enligt vilken informationsresurstyp den tillh?r.

PDL-tj?nsten beh?ver ett regelverk f?r att kunna avg?ra vilken typ av information som svaret i s?ktj?nsten inneh?ller. Ett exempel kan vara att g?ra skillnad p? vad som ?r en Remiss (V?rdbeg?ran, VBE) och ett Unders?kning (Unders?kningsresultat, UND). 

Ofta inneh?ller en v?rdapplikation endast en typ av information.

*Informationsresurstyper som hanteras*

|| Informationsresurstyp || Kod ||
|| Diagnos || DIA ||
|| Funktionsneds?ttning || FUN ||
|| L?kemedel Ordination/f?rskrivning || LAK ||
|| L?kemedel Utl?mning || LKM ||
|| PADL || PAD ||
|| V?rd- och omsorgstagare || PAT ||
|| Unders?kningsresultat || UND ||
|| Uppm?rksamhetsinformation || UPP ||
|| V?rdbeg?ran || VBE ||
|| V?rd- och omsorgstj?nst || VOT ||
|| V?rd- och omsorgskontakt || VKO ||
|| V?rd- och omsorgsdokument (ostrukturerad) || VOO ||
|| V?rd- och omsorgsplan (ostrukturerad) || VPO ||

##M?rka upp v?rdinformation med HSA-ID

S?kerhetstj?nsterna kr?ver att information som kontrolleras ?r uppm?rkt med HSA-ID:n fr?n HSA-katalogens struktur. N?r sp?rrar, patientrelationer och samtycken skapas s? m?rks de upp med HSA-ID:n som j?mf?rs enligt ett regelverk mot patientinformation. 

Uppm?rkning av patientinformation med HSA-ID:n *?r d?rf?r en f?ruts?ttning* vid en PDL-anpassning f?r att kunna f?lja V?rd- och omsorgsbranschens framtagna kontrakt kring s?kerhetstj?nsterna.

Detta arbete kan vara b?de komplext och omfattande om HSA-ID:n inte finns sedan innan. Erfarenhet har visat att det ?r ytterst viktigt att i ett tidigt skede g?ra en analys av vilken information som saknar HSA-ID.

###Om HSA fr?n Ineras hemsida
"HSA ?r en elektronisk katalog som inneh?ller kvalitetss?krade uppgifter om personer, funktioner och enheter i Sveriges kommuner, landsting och privata v?rdgivare."

[Generell information om HSA och dess inneb?rd finns p? Ineras hemsida](http://www.inera.se/TJANSTER--PROJEKT/HSA/ ).

##Webbaserad visare
Eftersom m?jligheten finns att anv?ndaren v?ljer information fr?n flera olika v?rdapplikationer om denne s?ker fr?n Regionportalen. D? presenteras denne med en vy d?r olika visare kan v?ljas.  I de fall det finns fler ?n en visare f?r vald information.

[://oppna-program-rp-pdl.googlecode.com/svn/wiki/images/pdl_inre_8.png](https)

Denna visare kan ?ppnas antingen som en iframe eller som en extern l?nk.

##Mottaga och tolka biljetter
F?r att f?rmedla vilka val som g?rs i PDL-tj?nsten s? skickas en PDL-biljett med till visaren. Visaren beh?ver d? begr?nsa urvalet av information som anv?ndaren har tillg?ng till baserat p? de Resurs-ID som finns i biljetten.

F?rutom PDL-biljetten s? finns ?ven en SAML-biljett att tillg? som kommer fr?n Ineras SITHS-federering. Inga val i PDL-tj?nsten f?r g?ras utan en starkt anv?ndare med ett V?rd och Behandling-uppdrag. 

###PDL-Biljett
Biljetten ?r en digitalt signerad XML struktur som inneh?ller information om anv?ndaren, patienten och vilken information som ?r vald.

V?rdapplikationen kan v?lja vilken struktur som Resurs-ID:n ska presenteras som i biljetten.

F?lt som ing?r i PDL-biljetten
|| F?ltnamn || Beskrivning ||
|| UserContext.employeeDisplayName || Anv?ndarens visningsnamn (F?rnamn Efternamn) ||
|| UserContext.employeeHsaId || Unikt HSA-ID f?r anv?ndaren ||
|| Patient.patientId || Patient-ID (20-101010-1010)||
|| Patient.patientDisplayName || Patientens visningsnamn (F?rnamn Efternamn) ||
|| Patient.sex || K?n p? patienten ||
|| Patient.age || Patientens ?lder ||
|| References || Strukturer som varierar mellan olika v?rdapplikationer ||

*N?r v?rdapplikationen tar emot biljetten s? beh?vs ett antal kriterier uppfyllas f?r att validera biljettens ?kthet*

 1.  H?mta ut signaturen
 1.  H?mta ut certifikatet
 1.  Verifiera certifikatets ?kthet
  * [Verifiera att certifikatet ?r utf?rdat av en betrodd SITHS CA-certifikat utf?rdare](http://www.inera.se/TJANSTER--PROJEKT/SITHS/Dokument-for-siths/CA-certifikat-SITHS/ )
  * Verifiera att certifikatet inte ?r tillbakadraget
  * Verifiera att HSA-ID (extraf?ltet: Serialnumber) i certifikatet ?verensst?mmer med PDL-tj?nstens serienummer
 1.  Verifiera meddelandets ?kthet genom att verifiera signaturen gentemot certifikatet
 1.  H?mta ut strukturen som inneh?ller Resurs-ID:n och visa upp den informationen f?r anv?ndaren

Denna hantering skiljer sig inte mot annan certifikatshantering men ?r viktig f?r att vara s?ker p? att biljetten inte har blivit p?verkad p? v?gen mellan PDL-tj?nsten och v?rdapplikationens visare.

I grundutf?randet s? skickas XML-biljetten skickas ?ver som ett POST-meddelande.

###SAML-biljett
D? PDL-biljetten endast verifierar att en viss anv?ndare har gjort ett antal val s? kan visaren ?ven beh?va identifiera av?ndarens identitet i de fallen att anv?ndaren inte redan ?r inloggad i v?rdapplikationens visare.

Om v?rdapplikationen st?djer federering med SAML 2.0 och SAMBI-profilen s? kan v?rdapplikationen ?teranv?nda den biljett som finns tillg?nglig fr?n PDL-tj?nsten eller h?mta ut en ny mha HSA-ID p? anv?ndaren.

I biljetten ?terfinns, f?rutom en stark identifiering av anv?ndaren, aktuellt medarbetaruppdrag.

*Resurser om Autentisiering och SAMBI*
 * Ytterligare [information om Autentisieringstj?nsten finns p? Ineras hemsida](http://www.inera.se/TJANSTER--PROJEKT/Sakerhetstjanster/Autentiseringstjanst/ )
 * Information om SAMBI och det nationella federeringsinitiativet som SAMBI ing?r i [?terfinns p? hemsidan f?r SAMBI](http://www.sambi.se/ )