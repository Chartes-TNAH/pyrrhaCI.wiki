Doivent rater : 

- estre5 : le lemma n'est pas autorisé
- amis/ami/NOMB.=s|GENRE=m|CAS=n|TEMPS=pst : la morph n'est pas autorisée
- PROperce : la POS n'est pas autorisée
- `on	on	PROimp	CAS=n|Pers.=3` doit faillir si la configuration `2	FORBIDDEN	POS	MORPH	PROind	PERS\.=` est chargée
  - En effet, cela interdit d'avoir `PERS` dans sa `morph` quand sa `POS` est égale à `PROind`
- `de	de	PRE	NOMB.=s|CAS=n` doit faillir si `1	ALLOWED_ONLY	POS	MORPH	PRE	MORPH=Empty` est dans la configuration
  - En effet, cela autorise uniquement la valeur `MORPH=empty` en `morph` quand `PRE` est en `POS`

Règles : 
```tsv
1 ALLOWED_ONLY POS MORPH PRE MORPH=Empty
2	FORBIDDEN	POS	MORPH	PROind	PERS\.=
```

Chacune de ces règles peut être annulée via : 

```yaml
- ignore:
  - "AllowedLemma:6:Estre5 est particulier au projet"  // AllowedLemma cible les règles du fichier allowed_lemma, ici pour le token n°6
  - "AllowedMorph:7:Autorise NOMB.=s|GENRE=m|CAS=n|TEMPS=pst" // Autorise la mauvaise morph pour le token 7
  - "1:12:Autorise autre chose que Morph=Empty sur le token de malgré sa POS=PRE"
```

```tsv
token	lemma	POS	morph
SOIGNORS	seignor	NOMcom	NOMB.=p|GENRE=m|CAS=n
or	or4	ADVgen	DEGRE=-
escoutez	escouter	VERcjg	MODE=imp|PERS.=2|NOMB.=p
que	que4	CONsub	MORPH=empty
Dés	Dieu	NOMpro	NOMB.=s|GENRE=m|CAS=n
vos	vos	PROperce	PERS.=2|NOMB.=p|GENRE=m|CAS=i
soit	estre5	VERcjg	MODE=sub|TEMPS=pst|PERS.=3|NOMB.=s
amis	ami	NOMcom	NOMB.=s|GENRE=m|CAS=n|TEMPS=pst
on	on	PROind	CAS=n|Pers.=3

III	trois	DETcar	NOMB.=p|GENRE=m|CAS=r
vers	vers1	NOMcom	NOMB.=p|GENRE=m|CAS=r
de	de	PRE	NOMB.=s|CAS=n
bone	bon	ADJqua	NOMB.=s|GENRE=f|CAS=r|DEGRE=p
estoire	estoire1	NOMcom	NOMB.=s|GENRE=f|CAS=r
se	si	ADVgen	DEGRE=-
je	je	PROper	PERS.=1|NOMB.=s|GENRE=m|CAS=n
les	il	PROper	PERS.=3|NOMB.=p|GENRE=m|CAS=r
vos	vos	PROper	PERS.=2|NOMB.=p|GENRE=m|CAS=i
devis	deviser	VERcjg	MODE=ind|TEMPS=pst|PERS.=1|NOMB.=s

Dou	de+le	PRE.DETdef	NOMB.=s|GENRE=m|CAS=r
premier	premier	ADJord	NOMB.=s|GENRE=m|CAS=r
roi	roi2	NOMcom	NOMB.=s|GENRE=m|CAS=r
de	de	PRE	MORPH=empty
France	France	NOMpro	NOMB.=s|GENRE=f|CAS=r
qui	qui	PROrel	NOMB.=s|GENRE=m|CAS=n
crestïens	crestiien	NOMcom	NOMB.=s|GENRE=m|CAS=n
devint	devenir	VERcjg	MODE=ind|TEMPS=psp|PERS.=3|NOMB.=s

Cil	cel	PROdem	NOMB.=s|GENRE=m|CAS=n
ot	avoir	VERcjg	MODE=ind|TEMPS=psp|PERS.=3|NOMB.=s
non	nom	NOMcom	NOMB.=s|GENRE=m|CAS=r
Cloovis	Clovis	NOMpro	NOMB.=s|GENRE=m|CAS=r
si	si	ADVgen	DEGRE=-
com	come1	CONsub	MORPH=empty
truis	trover	VERcjg	MODE=ind|TEMPS=pst|PERS.=1|NOMB.=s
en	en1	PRE	MORPH=empty
escrit	escrit	NOMcom	NOMB.=s|GENRE=m|CAS=r

Plus	plus	ADVgen	DEGRE=-
de	de	PRE	MORPH=empty
XX	vint	DETcar	NOMB.=p|GENRE=m|CAS=r
et	et	CONcoo	MORPH=empty
VI	sis2	DETcar	NOMB.=p|GENRE=m|CAS=r
anz	an	NOMcom	NOMB.=p|GENRE=m|CAS=r
fu	estre1	VERcjg	MODE=ind|TEMPS=psp|PERS.=3|NOMB.=s
li	le	DETdef	NOMB.=s|GENRE=m|CAS=n
rois	roi2	NOMcom	NOMB.=s|GENRE=m|CAS=n
Sarazins	Sarrasin	NOMpro	NOMB.=p|GENRE=m|CAS=n

Et	et	CONcoo	MORPH=empty
ne	ne1	ADVneg	MORPH=empty
trovit	trover	VERcjg	MODE=ind|TEMPS=psp|PERS.=3|NOMB.=s
nul	nul	DETind	NOMB.=s|GENRE=m|CAS=r
home	ome	NOMcom	NOMB.=s|GENRE=m|CAS=r
se	se	CONsub	MORPH=empty
il	il	PROper	PERS.=3|NOMB.=s|GENRE=m|CAS=n
an	en1	PRE	MORPH=empty
Deu	Dieu	NOMpro	NOMB.=s|GENRE=m|CAS=r
créist	croire	VERcjg	MODE=sub|TEMPS=ipf|PERS.=3|NOMB.=s
```