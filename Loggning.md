



# Loggning 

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
|| log_text || Text som beskriver vad anv?ndaren s?g i gr?nssnittet || ### UNDERS?KNINGSRESULTAT  <BR> [   ]  (   )  V?stra G?talandsregionen - Verksamhet Medicin Geriatrik och Akutmottagning ?stra ||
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