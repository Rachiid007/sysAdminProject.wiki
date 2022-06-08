## Risque de sécurité :    
Avec le service VoIP, lorsqu'on parle de risque de sécurité, on parle de la probabilité de perte ou d’exposition à une cyberattaque ou à une violation des données de votre système téléphonique VoIP. Cela peut être causé par ce qui est listé ci-dessous.       
* Vishing
* Déni de service
* Brute-force password attacks
* Pénétration du système par dépassement de tampon ou par d’autres méthodes

## Contre-mesures
**Vishing**           
Ce type d'attaque est impossible à empêcher car elle vise les clients et non le système le système VoIP. On ne peut que 
faire les suggestions suivantes aux clients : 
1. Ne pas répondre aux appels inconnus et décider de rappeler ou non après avoir écouté le message vocal si il y en a un
2. Si l'interlocuteur semble suspect, raccrocher et bloquer le.
3. Ne pas exécuter les actions voulues par l'interlocuteur à moins d'être certain de son intégrité.
4. Ne pas donner leurs informations personnelles importantes lorsqu'ils ne sont pas sûr de qui est leur interlocuteur.   
       
**Autres**      
Voici les solutions que le site de documentation sur [Asterix](https://wiki.asterisk.org/wiki/display/AST/SIP+Security+Events) recommande :    
* It is desirable to have named access-lists that are available across all channel drivers
* It is desirable to have both IP-generic (flooding) security as well as protocol-specific filtering built into Asterisk
* It is desirable to have each channel driver able to define what is "bad" and then describe what actions to take in the event of "bad" packets.
* It is desirable to have a packet filtering mechanism that is re-usable across all channel types.
* It may be desirable to have the ability to export actions to external programs based on filters defined in the channels, as whatever protective measures that are built into Asterisk may be insufficient or otherwise inappropriate based on the attack method.
* ACLs and actions should be capable of acting on channel-specific events, IP src/dst pattern matching, port pattern matching, session pattern matching, volume pattern matching
* Actions based on "bad" events should be both passive (standard ACLs) and active (dynamic filters that change based on behaviors)
* Actions and filters should APPLY IN BOTH DIRECTIONS OF IP COMMUNICATIONS. This means as an example and somewhat counter-intuitively, that SIP packets outbound from Asterisk to some remote endpoint should be able to be limited. This is in response to some remote devices being incapable of handling large volumes of certain packet types, or having call volumes (CPS) of a particular limit. It also helps reduce the (unusual) chance of Asterisk being an amplifier in DoS attacks.
* Dynamic filters should be stored across instantiations of Asterisk, including timers.
* External filters should be flushed and re-added at instantiations of Asterisk BEFORE channels are loaded.

On se basera donc sur touut cela pour mettre en place un service VoIP sécurisé.

## Sources
- https://aircall.io/fr/blog/best-practices-fr/les-bonnes-pratiques-en-matiere-de-risques-lies-a-la-securite-de-la-voip/#:~:text=Plus%20pr%C3%A9cis%C3%A9ment%2C%20le%20risque%20de,%C3%A9l%C3%A9ment%20essentiel%20%C3%A0%20toute%20entreprise.
- https://www.mybreev.international/post/vishing-recognize-and-protect-yourself-effectively
- https://wiki.asterisk.org/wiki/display/AST/SIP+Security+Events