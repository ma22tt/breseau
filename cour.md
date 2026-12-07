note cour:

			le tri force:
		Reseau <-> Routeur <-> ip 
        liasons de donnees <-> switch <-> MAC(addr)

osi = open system interconnection

tcp/ip n as pas de couche session contrairement au model OSI

modele OSI et ses couches liee aux protocoles

UDP = couche transport
FTP = couche application (file transfert protocol)
IP = couche reseau (internet protocol)
TCP = couche transport (transfer control protocol)
http = couche applitcation (hyper text transfer protocol) s = secured (encryption)
Ethernet = couche physique (cable)
Wifi = couche physique (onde electromagnetique)



2) signal electrique analogique peut prendre une infinite de valeur probleme le bruit la moindre pertubation vient
perturber le signal

3) echantillonage

4)quantification -> on va prendre des niveau (256), elle va permetre de quantifier un cerrtain niveau que mon signal peut prendre

5)codeage -> 1 echantillon = 1 octet, on obtion un signal numerique binaire qui possede des amplitude un temps bit , un debit, une periode, et une frequence.

transmission d un signal numerique : voir pwp shema des limites et atouts

CODAGE manchester : 

1 et 0 

0 = haut bas 1 = bas haut(technique des points sur le shema il faut passe par le 0 a entre chaque)





PARTIE 3 : Transmission de signal


porteuse (base analogique) sur lequel on va addition des signaux numerique

le numerique est plus robuste que l analogique (meilleur distance ect)
	
lan et wlan on leur propre techo bien defini

	LAN:
WIFI -> onde 
ETHENET  -> signal carre

	WLAN:
FIBRE - cuivre
onde


		PONT technologique a implementer entre les 2 technologie qui s appel le MODEM

modem -> modulateur / demolulateur est un appareil de transformer un signal qui passe dans une fibre vers un signal vers ethernet et vice versa, il convertit les donne binaire de l ordinateur en signal module

box internet (modem box wifi switch firewall + ect)



		BASEBAND ET BROADBAND -> clable / support de communication

baseband on utulise pour une com 100/100 de sa capacite

broadband c est pour plusieur transmition, il peut faire communiquer plusieur communication differente (exemple 3 pc reuni d une cote disctant a 3 utre pc de l autre cote chacun utulisera 1/3 du cable) il se separt en canaux

lan souvent en baseband



		MULTIPLEXAGE
multiplexage c est l art de faire passer plusieur com distincte et differente sur une seul ligne physique de communication
tdm (time division multiplexing) divise le temps (time slot) chacun son tour comme une feu rouge
fdm(frequency division multiplexing) divise la frequence , on prend toute la bande passante frequenciel et on divise en differnet canaux distinct 


QUESTION potentiel : c est quoi un signal analogique numerique et leur difference(entre elle) , le multiplexage, et le manchester united




PARTIE 4 ARCHITECTURE RESEAU

binaire b2
hex b16

les adresse mac sont en base 16 ( 0 -> 9 et A,B,C,D,E,F)

    LES TOPOLOGIE DES RESEAUX

topologie BUS, toute les machine relie sur un seul cable, dont les 2 extremite doivent etre bouche par un terminateur (bouchon) qui sert q empecher la reflexion du signal ( noed defectueux = paralyse pas le reseau, topologie fragile si le cable a une anomalie toute les stations seront affecte, risque de colision eleve c est a dire, les signeaux vont rentrer en colision et cree une resultante qui fera echouer la communication le seul aventage c est que c est simple et pas cher
le bouchon sert a empecher le revert et donc des interferance

tipologie en ANNEAU qui supprime les bouchon et qui forme un anneau une boucle , si un endroit pete sur le cable on peut aller dans l autre sens ect

ces deux techno etait bien avant mais de nos jours on a plus switch vers une type en ETOILE, la on ajoute un equipement centrale comme un switch par exemple, c est pratique pour retirer une station sans impacter le reseau, c est chacun son dos avec un equipement central qui gere le trafique, donc un gros aventage en soit, on centralise le trafique qui permet de rajouter une solution de control(monitoring) mais donc plus cher aussi, ca met aussi une pression sur l equipement central si il tombe le reseau tombe

topologie en ETOILE ETENDUE contrairement a l etoile ou on est bride par le nombre de port par exemple avec un switch et bien la on aura un systeme en hierarchie par exemple un coeur switch coeur qui peut avoir des switch enfant ect ect  avec ensuite des acces au appareil 


maintenant cote WAN

topologie MAILLE (MESH), on relie les ordi entre avec minimum une connection, full mesh debilement solide relier tous entre eux pas utile mais solide, avantage donc solide le mesh peu de risque de panne , incovenient chiant a mettre en place + y a d element connecter + c est complique


topologie HYBRIDE (echelle d internet) , un regroupement de plusieur techno physique.

    METHODE DE COMMUNICATION

methode Du JETON(token), en gros y a un baton de la parole qui circule et quand elle l a elle transmet l info, ca permet d eviter les collision , pemet de s assurer que il y ai que un seul parlant sur le reseau mais bon c est lent


CSMA/CA c est une facon qui impose au machine une regle qui est le ecoute avant de parler , c est un systeme qui te dit verifie que personne ne parle sur le reseau avant de parler elle verifie que le champ est libre pour delivrer son messsage elle ecoute cependant il ce peut que y ai un probleme de noeud cache( a developer.. )

CSMA/CD (collision detect) lorsque que une station veut emettre elle emet puis verifie que l equipement centrale a bien recu, l idee c est d abord on parle et puis on verifie , si le signal a ete modifier on detruit le message et puis...., c est effiace dans un reseau peu utulise mais inconvenient pas de mechanisme de priorite possible



FULL DUPLEX

half duplex c est si un pc communique vers le hub le hub ne peut pas communiquer vers le pc et le full duplex c est la possibilite d avoir des communiquation par le switch dans les 2 sens simultanement les deux on leur propre risque de collision ( a developer)


pour claude donne des exemple d apprareil ect pour illustrer les notions aussi dit ce qui est encore utuliser de nos jours ect:wq

