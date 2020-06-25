# Agilný vývoj (Scrum)
Metodika Scrum sa zakladá na **samo-organizovaných tímoch**. Pokyny a príkazy neprichádzajú od nadriadených či projektového manažéra, ale práca je organizovaná tímom samotným. To predstavuje výrazný rozdiel oproti klasickým metódam projektového riadenia. 

V tíme pracujúcom podľa Scrum nájdeme vždy **tri nasledovné roly**: 
* Product owner –  predstavuje požiadavky a určuje ich prioritu.
* Scrum master – stará sa o dodržiavanie Scrum procesov počas projektu a zabezpečuje, že tím venuje maximum svojho času vývoju a nie je rušený okolím.
* Tím – tím developerov participujúcich na analýze, vývoji, testovaní...

Všetky roly spolu tvoria tím, ktorý je ako celok zodpovedný za odovzdanie produktu. 
Na projekte sa pracuje v niekoľkých šprintoch, ktoré majú vopred stanovenú dobu trvania (zvyčajne 2 týždne). Typické sú stretnutia tímu na dennej báze. Na konci každého šprintu by mal byť produkt hotový, resp. jeho časť, ktorú je možné ukázať zákazníkovi a získať od neho spätnú väzbu.  
 
# Šprinty
* Semester je rozdelený do 2-3 šprintov. Na začiatku semestra sa vytvorí backlog obsahujúci množstvo taskov, ktorým sa tím bude v priebehu projektu venovať. Pred spustením každého šprintu je potrebný planning, kde sa prerozdelia prioritné tasky a budú sa v konkrétnom šprinte riešiť. 
* Každý má priradené svoje tasky. Tím vzájomne spolupracuje, takže v prípade potreby môže člen tímu konzultovať task na stretnutí či požiadať o pomoc iného kódera. Tímu koordinačne pomáha aj Scrum master. 
* Rozdelenie tímu je takéto:
> * Andrej Rábek – frontend (FE)- automatické GUI testy
> * Braňo Tvrdý – frontend – vývoj funkcionalít
> * Marek Zorvan – backend (BE) - deploy, AWS
> * Matej Kopera – backend - GitHub actions
* Na konci šprintu sa spraví demo, kde sa zhrnie všetko, na čom tím pracoval počas šprintu. Vyhodnotí sa šprint, či sa stihli naplniť všetky ciele. Ak nie, hľadá sa príčina prečo, aby sa zabránilo podobným chybám v ďalších šprintoch. 
Github
* Na sledovanie pracovného workflow sa používa nástroj Github. 
* Každý šprint má v Githube vytvorený samostatný board, kde je možné vidieť progres. Obsahuje kategórie User Story, To Do, Doing, Review a Closed. Kóder si presúva pridelené tasky podľa toho, v akom štádiu práve sú. Keď sa z User Story presunie task do To Do, priradí sa konkrétnemu programátorovi. 
* Súčasťou každého tasku je code review, čo spraví iný kóder. Až potom je možný merge.  

 
# Used tools
 
 
# Development process
* Hlavným branchom je "develop" 
* Developeri si vytvárajú vlastne branche, na ktorých vyvíjajú. 
* Následne po dokončení požiadajú o pull request. 
* Pre mergnutie pull requestu sú potrebné 2 podmienky: 
1. je potrebné, aby aspoň jedna osoba spravila review 
2. build musí prejsť úspešne 
* CI/CD 
* Typy testov 
o	Unit tests – na FE aj BE
o	Automated GUI tests 
* Coding guidelines – používa sa model-view-controller (MVC) 
 		    – práca je rozdelená na FE a BE
# Meetings
* Tím sa stretáva dvakrát do týždňa. Stretnutie začína stand-upom, kde každý povie, čo od posledného stretnutia spravil. Nasledujú otázky v prípade problémov či nezrovnalostí a  plánovanie ďalšieho postupu. 
* Pokiaľ sa člen tímu nemôže zúčastniť stretnutia, je potrebné o tom informovať ostatných.

# Komunikačné kanály
* Na komunikáciu sa využíva: 
* * Discord _(https://discord.gg/MbhPwUg)_
* * Slack _(www.fri-team-group.slack.com)_
* * Github _(https://github.com/fri-team/Swapify)  _
* Slack – hlavný komunikačný kanál pre písomnú komunikáciu
* Discord umožňuje aj audio hovory a zdieľanie obrazovky, čím je možné zefektívniť komunikáciu. 
* Github obsahuje prehľad taskov. Pomocou neho sledujeme pracovný workflow. Umožňuje pridávať k taskom bližšiu špecifikáciu a popisy, a tiež aj komentáre, vďaka ktorým je možné aktualizovať ich status.

