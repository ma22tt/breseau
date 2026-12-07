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


