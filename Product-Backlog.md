### Product Backlog (User Stories)

| ID | Roll | User Story | Prioritet | Sprint | Ägare | Estimat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **US001** | System admin | Som systemadmin vill jag ha tillgång till systemet som tillåter mig att genomföra ändringar av säsongspriser utan att behöva ändra i systemkoden. | 2 | n/a | n/a | 8 |
| **US002** | Bokningsadmin | Som bokningsadministratör vill jag manuellt kunna mata in kundens information i systemet för att hantera bokningar som görs via mail eller telefon. | 1 | n/a | n/a | 5 |
| **US003** | Bokningsadmin | Som bokningsadministratör vill jag kunna skapa en bokning och koppla kund, logi, utrustning och andra tjänster till samma boknings-ID för att samla kundens bokning på ett ställe.[cite: 1] | 1 | n/a | n/a | 13 |
| **US004** | Bokningsadmin | Som bokningsadministratör vill jag kunna bocka av in- och utcheckning av gäster så jag har en överskådlig blick över hur beläggning ser ut samt så städarna får en överblick över rum som kan städas.[cite: 1] | 3 | n/a | n/a | 5 |
| **US005** | Bokningsadmin | Som bokningsadministratör vill jag kunna se bokningens status för att snabbt kunna avgöra om den exempelvis är preliminär, bekräftad, delbetald, betald eller avbokad.[cite: 1] | 1 | n/a | n/a | 3 |
| **US006** | Bokningsadmin | Som bokningsadministratör vill jag kunna ändra och avboka en bokning samt se tidigare ändringar för att kunna hantera kundens bokningshistorik. | 1 | n/a | n/a | 3 |
| **US007** | Marknadschef | Som marknadschef vill jag manuellt kunna justera och godkänna kreditgränser och bokningsförfrågningar baserat på olika företags förfrågningar. | 1 | n/a | n/a | 5 |
| **US008** | Ski-shop anställd | Som arbetare i skishopen vill jag kunna hantera, lägga till och arkivera artiklar ur systemet.[cite: 1] | 2 | n/a | n/a | 3 |
| **US009** | Ski-shop anställd | Som arbetare i skishopen vill jag kunna se och lägga till och ta bort skidutrustning i kundens bokningar, för att samla allt på ett ställe.[cite: 1] | 1 | n/a | n/a | 5 |
| **US010** | Ski-shop anställd | Som arbetare i skishopen vill jag kunna skriva ut listor av medlemmar vid varje lektionstillfälle som skidläraren kan använda som underlag för planering.[cite: 1] | 2 | n/a | n/a | 2 |
| **US011** | Ekonomichef | Som ekonomichef vill jag kunna få underlag för fakturering så att jag enkelt kan få en översiktlig blick.[cite: 1] | 2 | n/a | n/a | 3 |
| **US012** | Ledningsstöd | Som marknadschef vill jag kunna ta fram rapporter och statistik över verksamheten för att kunna följa upp verksamheten och fatta beslut baserat på historisk data.[cite: 1] | 1 | n/a | n/a | 3 |

---

### Infrastructure Backlog (Tekniska Enablers)

| ID | Beskrivning | Prioritet | Sprint | Ägare | Estimat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **IF001** | Databasdesign och ER-modellering: modellera konceptuellt och logiskt ER-diagram utifrån verksamhetens ny-läge (kunder, enheter, bokningar, utrustning, transaktioner). | 1 | n/a | n/a | 8 |
| **IF002** | Solution-arkitektur & EF-core: Skapa flerskiktsarkitektur i Visual Studio. Konfigurera DBContext för anslutning till MS SQL databas. | 1 | n/a | n/a | 13 |
| **IF003** | Grundläggande rollbaserad autentisering och lösenordshashing: Skapa grundläggande autentisering för de olika definierade rollerna i systemet.[cite: 1] Använd fördefinierad hashingmetod för att säkerställa säker lagring av lösenord. | 1 | n/a | n/a | 8 |