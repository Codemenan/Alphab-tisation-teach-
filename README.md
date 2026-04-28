from reportlab.lib.pagesizes import A4

from reportlab.lib import colors

from reportlab.lib.units import cm

from reportlab.platypus import (

    SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle,

    HRFlowable, PageBreak, KeepTogether

)

from reportlab.lib.enums import TA_CENTER, TA_LEFT, TA_RIGHT, TA_JUSTIFY



W, H = A4

CW = W - 4*cm  # content width



# ── Palette ──────────────────────────────────────────────────────────────────

VERT_F   = colors.HexColor("#166534")

VERT_M   = colors.HexColor("#16A34A")

VERT_CL  = colors.HexColor("#DCFCE7")

VERT_MID = colors.HexColor("#BBF7D0")

BLEU_N   = colors.HexColor("#1A2E5A")

BLEU_V   = colors.HexColor("#2563EB")

BLEU_CL  = colors.HexColor("#DBEAFE")

TEAL     = colors.HexColor("#0F766E")

TEAL_CL  = colors.HexColor("#CCFBF1")

ORANGE   = colors.HexColor("#EA580C")

ORANGE_CL= colors.HexColor("#FFEDD5")

VIOLET   = colors.HexColor("#7C3AED")

VIOLET_CL= colors.HexColor("#EDE9FE")

ROSE     = colors.HexColor("#BE185D")

ROSE_CL  = colors.HexColor("#FCE7F3")

AMBER    = colors.HexColor("#B45309")

AMBER_CL = colors.HexColor("#FEF3C7")

GRIS_F   = colors.HexColor("#F8FAFC")

GRIS_B   = colors.HexColor("#CBD5E1")

GRIS_T   = colors.HexColor("#475569")

BLANC    = colors.white

JAUNE    = colors.HexColor("#FEF08A")

NOIR     = colors.HexColor("#1E293B")



# ── Style helper ─────────────────────────────────────────────────────────────

_sc = 0

def S(fs=10, tc=NOIR, fn="Helvetica", al=TA_LEFT, ld=None, **kw):

    global _sc; _sc += 1

    from reportlab.lib.styles import ParagraphStyle

    return ParagraphStyle(f"s{_sc}", fontSize=fs, textColor=tc, fontName=fn,

                          alignment=al, leading=ld or fs*1.35, **kw)



def sp(h=6): return Spacer(1, h)

def hr(): return HRFlowable(width="100%", thickness=0.5, color=GRIS_B, spaceAfter=4)



# ── Composants ────────────────────────────────────────────────────────────────

def banner(title, sub="", bg=VERT_F, tc=BLANC, sc=VERT_CL):

    rows = [[Paragraph(title, S(24,tc,"Helvetica-Bold",TA_CENTER,30))]]

    if sub: rows.append([Paragraph(sub, S(11,sc,"Helvetica",TA_CENTER,14))])

    t = Table(rows, colWidths=[CW])

    t.setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),bg),

        ("TOPPADDING",(0,0),(-1,-1),12),("BOTTOMPADDING",(0,0),(-1,-1),12),

        ("LEFTPADDING",(0,0),(-1,-1),16)]))

    return t



def stitle(text, bg=VERT_M, icon=""):

    lbl = f"{icon}  {text}" if icon else text

    t = Table([[Paragraph(lbl, S(10,BLANC,"Helvetica-Bold",TA_LEFT,13))]],colWidths=[CW])

    t.setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),bg),

        ("TOPPADDING",(0,0),(-1,-1),7),("BOTTOMPADDING",(0,0),(-1,-1),7),

        ("LEFTPADDING",(0,0),(-1,-1),12)]))

    return t



def igrid(rows, w1=4.5*cm):

    from reportlab.lib.styles import ParagraphStyle

    w2 = CW - w1

    data=[[Paragraph(f"<b>{l}</b>",S(8.5,GRIS_T)),Paragraph(v,S(9.5,NOIR))] for l,v in rows]

    t=Table(data,colWidths=[w1,w2])

    t.setStyle(TableStyle([("BACKGROUND",(0,0),(0,-1),BLEU_CL),("BACKGROUND",(1,0),(1,-1),GRIS_F),

        ("GRID",(0,0),(-1,-1),0.5,GRIS_B),("VALIGN",(0,0),(-1,-1),"MIDDLE"),

        ("TOPPADDING",(0,0),(-1,-1),5),("BOTTOMPADDING",(0,0),(-1,-1),5),("LEFTPADDING",(0,0),(-1,-1),8)]))

    return t



def phases(data):

    hdr=[Paragraph(h,S(9,BLANC,"Helvetica-Bold",TA_CENTER)) for h in ["Durée","Phase","Activité","Matériel"]]

    rows=[hdr]

    for dur,tit,act,mat,bg in data:

        rows.append([Paragraph(dur,S(9,BLEU_N,"Helvetica-Bold",TA_CENTER)),

                     Paragraph(f"<b>{tit}</b>",S(9,BLEU_N,"Helvetica-Bold")),

                     Paragraph(act,S(8.5,NOIR)),Paragraph(mat,S(8,GRIS_T,"Helvetica-Oblique"))])

    cw=[1.8*cm,3.8*cm,CW*0.53,CW*0.25]

    t=Table(rows,colWidths=cw,repeatRows=1)

    ts=TableStyle([("BACKGROUND",(0,0),(-1,0),BLEU_N),("GRID",(0,0),(-1,-1),0.5,GRIS_B),

        ("VALIGN",(0,0),(-1,-1),"TOP"),("TOPPADDING",(0,0),(-1,-1),5),

        ("BOTTOMPADDING",(0,0),(-1,-1),5),("LEFTPADDING",(0,0),(-1,-1),6)])

    for i,(_,_,_,_,bg) in enumerate(data,1): ts.add("BACKGROUND",(0,i),(-1,i),bg)

    t.setStyle(ts); return t



def actbox(num,title,dur,obj,steps,mat,c=VERT_M,bg=VERT_CL):

    head=Table([[Paragraph(f"<b>Activité {num}</b>",S(10,BLANC,"Helvetica-Bold")),

                 Paragraph(f"<b>{title}</b>",S(10,BLANC,"Helvetica-Bold")),

                 Paragraph(f"⏱ {dur}",S(9,JAUNE,"Helvetica-Bold",TA_CENTER))]],

               colWidths=[2.8*cm,CW-2.8*cm-2.2*cm,2.2*cm])

    head.setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),c),

        ("TOPPADDING",(0,0),(-1,-1),7),("BOTTOMPADDING",(0,0),(-1,-1),7),

        ("LEFTPADDING",(0,0),(-1,-1),10),("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

    body=Table([[Paragraph("<b>Objectif</b>",S(9.5,VERT_F,"Helvetica-Bold")),Paragraph(obj,S(9.5,NOIR))],

                [Paragraph("<b>Déroulement</b>",S(9.5,VERT_F,"Helvetica-Bold")),Paragraph(steps,S(9.5,NOIR))],

                [Paragraph("<b>Matériel</b>",S(9.5,VERT_F,"Helvetica-Bold")),Paragraph(mat,S(9,GRIS_T,"Helvetica-Oblique"))]],

               colWidths=[2.8*cm,CW-2.8*cm])

    body.setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),bg),("GRID",(0,0),(-1,-1),0.5,GRIS_B),

        ("VALIGN",(0,0),(-1,-1),"TOP"),("TOPPADDING",(0,0),(-1,-1),5),

        ("BOTTOMPADDING",(0,0),(-1,-1),5),("LEFTPADDING",(0,0),(-1,-1),10)]))

    return KeepTogether([head,body,sp(8)])



def tipbox(text,lbl="Conseil formateur",c=ORANGE,bg=ORANGE_CL):

    t=Table([[Paragraph(f"<b>{lbl}</b>",S(8,BLANC,"Helvetica-Bold")),Paragraph(text,S(9.5,NOIR))]],

            colWidths=[3.2*cm,CW-3.2*cm])

    t.setStyle(TableStyle([("BACKGROUND",(0,0),(0,-1),c),("BACKGROUND",(1,0),(1,-1),bg),

        ("GRID",(0,0),(-1,-1),0.5,GRIS_B),("VALIGN",(0,0),(-1,-1),"MIDDLE"),

        ("TOPPADDING",(0,0),(-1,-1),7),("BOTTOMPADDING",(0,0),(-1,-1),7),("LEFTPADDING",(0,0),(-1,-1),10)]))

    return t



def ftxt(num,tot): 

    return Paragraph(f"Programme « Lire, Écrire, Vivre » — MODULE 2 | Page {num}/{tot} | "

                     "Reproduction autorisée à des fins pédagogiques non commerciales",

                     S(7.5,GRIS_T,al=TA_CENTER,ld=10))



def wlines(n=4,h=2*cm):

    t=Table([[""] for _ in range(n)],colWidths=[CW],rowHeights=[h]*n)

    t.setStyle(TableStyle([("GRID",(0,0),(-1,-1),0.5,GRIS_B),("BACKGROUND",(0,0),(-1,-1),GRIS_F)]))

    return t



def prog_table(rows,bgs):

    hdr=[Paragraph(h,S(9,BLANC,"Helvetica-Bold")) for h in rows[0]]

    data=[hdr]+[[Paragraph(c,S(9,BLEU_N,"Helvetica-Bold") if i==0 else S(9,NOIR)) for i,c in enumerate(r)] for r in rows[1:]]

    cw=[3*cm,4*cm,CW-7*cm]

    t=Table(data,colWidths=cw)

    ts=TableStyle([("BACKGROUND",(0,0),(-1,0),BLEU_N),("GRID",(0,0),(-1,-1),0.5,GRIS_B),

        ("VALIGN",(0,0),(-1,-1),"TOP"),("TOPPADDING",(0,0),(-1,-1),6),

        ("BOTTOMPADDING",(0,0),(-1,-1),6),("LEFTPADDING",(0,0),(-1,-1),8)])

    for i,bg in enumerate(bgs,1): ts.add("BACKGROUND",(0,i),(-1,i),bg)

    t.setStyle(ts); return t



def vocab_row(mots_list, cat_color=VERT_M):

    """2 vocab cards side by side"""

    def card(mot,phon,defn,ex):

        t=Table([[Paragraph(f"<b>{mot}</b>",S(11,cat_color,"Helvetica-Bold")),

                  Paragraph(phon,S(8.5,GRIS_T,"Helvetica-Oblique"))],

                 [Paragraph(defn,S(9,NOIR)),""],

                 [Paragraph(f"<i>{ex}</i>",S(8.5,GRIS_T,"Helvetica-Oblique")),""]],

                colWidths=[CW/2*0.58,CW/2*0.42])

        t.setStyle(TableStyle([("SPAN",(0,1),(1,1)),("SPAN",(0,2),(1,2)),

            ("BACKGROUND",(0,0),(-1,0),GRIS_F),("GRID",(0,0),(-1,-1),0.5,GRIS_B),

            ("TOPPADDING",(0,0),(-1,-1),5),("BOTTOMPADDING",(0,0),(-1,-1),5),("LEFTPADDING",(0,0),(-1,-1),8)]))

        return t

    row=[]

    for item in mots_list[:2]:

        row.append(card(*item))

    while len(row)<2: row.append("")

    t=Table([row],colWidths=[CW/2-0.2*cm,CW/2-0.2*cm])

    t.setStyle(TableStyle([("TOPPADDING",(0,0),(-1,-1),2),("BOTTOMPADDING",(0,0),(-1,-1),2),

                            ("LEFTPADDING",(0,0),(-1,-1),2),("RIGHTPADDING",(0,0),(-1,-1),2)]))

    return t



def syl_table(consonnes):

    voyelles=["A","E","I","O","U"]

    hdr=[Paragraph("<b>+</b>",S(11,BLANC,"Helvetica-Bold",TA_CENTER))]+\

        [Paragraph(f"<b>+{v}</b>",S(11,BLANC,"Helvetica-Bold",TA_CENTER)) for v in voyelles]

    rows=[hdr]

    bgs=[BLEU_N,VERT_CL,BLEU_CL,TEAL_CL,ORANGE_CL,VIOLET_CL]

    for i,(cons,col) in enumerate(consonnes):

        row=[Paragraph(f"<b>{cons}</b>",S(13,col,"Helvetica-Bold",TA_CENTER))]

        for v in voyelles:

            row.append(Paragraph(cons+v,S(14,col,"Helvetica-Bold",TA_CENTER)))

        rows.append(row)

    cw=[1.8*cm]+[(CW-1.8*cm)/5]*5

    t=Table(rows,colWidths=cw)

    ts=TableStyle([("BACKGROUND",(0,0),(-1,0),BLEU_N),("GRID",(0,0),(-1,-1),1,GRIS_B),

        ("ALIGN",(0,0),(-1,-1),"CENTER"),("VALIGN",(0,0),(-1,-1),"MIDDLE"),

        ("TOPPADDING",(0,0),(-1,-1),8),("BOTTOMPADDING",(0,0),(-1,-1),8)])

    for i,(_,_) in enumerate(consonnes,1):

        ts.add("BACKGROUND",(0,i),(-1,i),bgs[i])

    t.setStyle(ts); return t



# ════════════════════════════════════════════════════════════════════════════

def build(path):

    doc=SimpleDocTemplate(path,pagesize=A4,topMargin=1.5*cm,bottomMargin=1.5*cm,

                          leftMargin=2*cm,rightMargin=2*cm)

    s=[]



    # ── COUVERTURE ──────────────────────────────────────────────────────────

    s+=[sp(18)]

    s.append(Table([[Paragraph("PROGRAMME  « LIRE · ÉCRIRE · VIVRE »",

        S(12,VERT_M,"Helvetica-Bold",TA_CENTER))]],colWidths=[CW]))

    s+=[sp(10)]

    cover=Table([[Paragraph("MODULE 2",S(46,VERT_F,"Helvetica-Bold",TA_CENTER,54))]],colWidths=[CW])

    cover.setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),VERT_CL),

        ("BOX",(0,0),(-1,-1),3,VERT_M),("TOPPADDING",(0,0),(-1,-1),20),

        ("BOTTOMPADDING",(0,0),(-1,-1),20)]))

    s.append(cover); s+=[sp(10)]

    s.append(Table([[Paragraph("Je lis des mots",S(22,BLANC,"Helvetica-Bold",TA_CENTER,26))]],colWidths=[CW]))

    s[-1].setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),VERT_F),

        ("TOPPADDING",(0,0),(-1,-1),12),("BOTTOMPADDING",(0,0),(-1,-1),12)]))

    s+=[sp(18)]

    meta=Table([

        [Paragraph("<b>Durée</b>",S(10,GRIS_T)),Paragraph("3 mois — 36 séances de 2h",S(10,NOIR))],

        [Paragraph("<b>Prérequis</b>",S(10,GRIS_T)),Paragraph("Module 1 validé — maîtrise des 26 lettres et syllabes directes",S(10,NOIR))],

        [Paragraph("<b>Objectif</b>",S(10,GRIS_T)),Paragraph("Lire et comprendre des mots courants liés à 5 thèmes de vie",S(10,NOIR))],

        [Paragraph("<b>Contenu</b>",S(10,GRIS_T)),Paragraph("Vue d'ensemble · 6 fiches séance · 4 fiches apprenant · Tableau des syllabes",S(10,NOIR))],

    ],colWidths=[4*cm,CW-4*cm])

    meta.setStyle(TableStyle([("BACKGROUND",(0,0),(0,-1),GRIS_F),("BACKGROUND",(1,0),(1,-1),BLANC),

        ("GRID",(0,0),(-1,-1),0.5,GRIS_B),("TOPPADDING",(0,0),(-1,-1),8),

        ("BOTTOMPADDING",(0,0),(-1,-1),8),("LEFTPADDING",(0,0),(-1,-1),10),("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

    s.append(meta)

    s+=[sp(5),ftxt(1,28),PageBreak()]



    # ── VUE D'ENSEMBLE ──────────────────────────────────────────────────────

    s.append(banner("VUE D'ENSEMBLE — MODULE 2","Je lis des mots",BLEU_N))

    s+=[sp(10)]

    s.append(Paragraph("Objectifs généraux du module",S(12,BLEU_N,"Helvetica-Bold",spaceAfter=4)))

    for o in ["Décoder des mots nouveaux grâce aux syllabes acquises au Module 1",

              "Enrichir le vocabulaire dans 5 domaines de la vie quotidienne",

              "Reconnaître des mots écrits dans des contextes réels (étiquettes, panneaux, ordonnances…)",

              "Remplir les champs simples d'un formulaire",

              "Lire une liste de courses, un ticket de bus, un horaire simple"]:

        s.append(Paragraph(f"✔  {o}",S(9.5,NOIR,ld=13,leftIndent=14,firstLineIndent=-10,spaceAfter=2)))

    s+=[sp(8)]

    s.append(Paragraph("Progression des 12 semaines",S(12,BLEU_N,"Helvetica-Bold",spaceAfter=4)))

    s.append(prog_table(

        [["Période","Thème","Compétences clés"],

         ["Sem. 1–2","La santé","Ordonnance, vocabulaire du corps, urgences, rendez-vous médical"],

         ["Sem. 3–4","Les transports","Plan de bus/métro, ticket, panneaux, horaires"],

         ["Sem. 5–6","Les commerces","Étiquette, prix, liste de courses, caisse, rayon"],

         ["Sem. 7–8","Le logement","Facture EDF/eau, loyer, quittance, noms des pièces"],

         ["Sem. 9–10","L'école","Carnet de liaison, convocation, mot d'absence, cantine"],

         ["Sem. 11–12","Révision & bilan","Dictée de mots, auto-évaluation, préparation Module 3"]],

        [VERT_CL,BLANC,VERT_CL,BLANC,VERT_CL,BLANC]))

    s+=[sp(8)]

    s.append(tipbox("Au Module 2, l'entrée dans la lecture se fait TOUJOURS par des supports authentiques : "

        "vraie ordonnance fictive, vrai plan de bus, vrai ticket. L'adulte doit voir l'utilité immédiate "

        "de ce qu'il apprend. Ne jamais travailler sur des textes inventés sans ancrage dans le réel.",

        lbl="Principe fondamental",c=VERT_F,bg=VERT_CL))

    s+=[sp(6),ftxt(2,28),PageBreak()]



    # ── TABLEAU DES SYLLABES ────────────────────────────────────────────────

    s.append(banner("TABLEAU DE RÉFÉRENCE","Les syllabes directes — toutes les consonnes",BLEU_N))

    s+=[sp(10)]

    s.append(Paragraph("Ce tableau est affiché en permanence dans la salle de classe. "

        "Les apprenants l'utilisent pour déchiffrer les mots inconnus.",S(9.5,GRIS_T,"Helvetica-Oblique")))

    s+=[sp(8)]

    s.append(stitle("GROUPE 1 — Consonnes du Module 1 (acquises)"))

    s+=[sp(6)]

    s.append(syl_table([("M",VERT_F),("L",BLEU_N),("R",ORANGE),("S",VIOLET),("T",TEAL),("P",ROSE)]))

    s+=[sp(8)]

    s.append(stitle("GROUPE 2 — Nouvelles consonnes du Module 2",VERT_M))

    s+=[sp(6)]

    s.append(syl_table([("B",BLEU_V),("D",VERT_M),("F",AMBER),("N",VIOLET),("C",TEAL),("V",ROSE)]))

    s+=[sp(8)]

    s.append(tipbox("Afficher ce tableau en grand format (A3 minimum) sur le mur de la classe dès la première "

        "séance du Module 2. Les apprenants y reviennent spontanément pour décoder des mots. "

        "C'est leur premier outil d'autonomie en lecture.",lbl="Affichage classe",c=BLEU_V,bg=BLEU_CL))

    s+=[sp(6),ftxt(3,28),PageBreak()]



    # ── SÉANCE M2-S1 ────────────────────────────────────────────────────────

    s.append(banner("FICHE SÉANCE 1","Semaine 1 — La santé : lire une ordonnance",VERT_F))

    s+=[sp(8)]

    s.append(igrid([("Durée","2 heures"),

        ("Niveau","Module 2 — début"),

        ("Compétences","Vocabulaire médical, déchiffrage de mots courants, lecture d'un document authentique"),

        ("Objectif","L'apprenant identifie les informations clés d'une ordonnance fictive"),

        ("Matériel","Ordonnances fictives plastifiées, flashcards santé, feutres effaçables, glossaire santé")]))

    s+=[sp(10)]

    s.append(stitle("DÉROULEMENT DE LA SÉANCE",VERT_M))

    s+=[sp(6)]

    s.append(phases([

        ("10 min","Rituel","Révision : lecture du tableau des syllabes Groupe 1. Chaque apprenant lit une ligne.","Tableau des syllabes",VERT_CL),

        ("20 min","Vocabulaire santé","Flashcards illustrées : médecin, pharmacie, hôpital, ordonnance, médicament, fièvre. Prononciation + syllabation collective.","20 flashcards illustrées",BLANC),

        ("25 min","L'ordonnance mystère","Distribuer l'ordonnance fictive. Observation libre 3 min, puis questions guidées : 'Qui a écrit ce document ? Pour qui ?' Entourer les mots connus en vert.","Ordonnances plastifiées x12",VERT_CL),

        ("25 min","Lire la posologie","Décoder les instructions : '2 comprimés matin et soir pendant 5 jours'. Relier dose/moment.","Fiche exercice posologie",BLANC),

        ("20 min","Jeu de rôle","Par binômes : le médecin explique l'ordonnance au patient. Répétition 2 fois (rôles inversés).","Ordonnances, blouses optionnelles",VERT_CL),

        ("10 min","Bilan","Chaque apprenant explique oralement à son voisin comment prendre le médicament.","—",AMBER_CL),

    ]))

    s+=[sp(8)]

    s.append(stitle("ACTIVITÉS DÉTAILLÉES",VERT_F))

    s+=[sp(6)]

    s.append(actbox("1","L'ordonnance mystère","25 min",

        "Développer la lecture en contexte réel et identifier les mots clés d'un document médical.",

        "<b>Étape 1 — Observation (5 min)</b> : Distribuer l'ordonnance fictive. Consigne : "

        "'Regardez ce document 3 minutes sans l'aide du formateur. Qu'est-ce que c'est ? "

        "À quoi ça sert ?'<br/>"

        "<b>Étape 2 — Repérage (10 min)</b> : Entourer en VERT les mots que l'on reconnaît, "

        "en ROUGE les mots inconnus. Faire l'inventaire collectif au tableau.<br/>"

        "<b>Étape 3 — Décodage guidé (10 min)</b> : Le formateur syllabe les mots difficiles "

        "avec le groupe. Construction d'un mini-glossaire collectif sur feuille murale.<br/>"

        "<b>Différenciation</b> : Pour les apprenants les plus avancés, demander de recopier "

        "le nom du médicament et la posologie dans leur carnet.",

        "Ordonnances fictives plastifiées A4, feutres effaçables (vert + rouge), feuille murale"))

    s.append(actbox("2","Le jeu de rôle médical","20 min",

        "Utiliser le vocabulaire médical à l'oral pour consolider la compréhension de l'écrit.",

        "<b>Scénario</b> : Le médecin remet l'ordonnance et explique les instructions. "

        "Le patient pose au moins 2 questions.<br/>"

        "<b>Questions suggérées pour le patient</b> :<br/>"

        "— 'Combien de comprimés je prends le matin ?'<br/>"

        "— 'Pendant combien de jours ?'<br/>"

        "— 'Est-ce que je peux prendre ce médicament si j'allaite ?'<br/>"

        "<b>Rotation des rôles</b> après 10 minutes. Le formateur circule et note les difficultés "

        "pour la prochaine séance.",

        "Cartes de rôles (médecin/patient), ordonnances, optionnel : blouses blanches en papier",

        TEAL,TEAL_CL))

    s.append(tipbox("Certains apprenants ont des expériences douloureuses avec le système médical "

        "(incompréhension, mauvaise prise en charge). Créez un espace bienveillant et valorisez "

        "leur vécu : 'Est-ce que cela vous est déjà arrivé ?' Sans forcer les confidences.",

        lbl="Sensibilité culturelle",c=ROSE,bg=ROSE_CL))

    s+=[sp(6),ftxt(4,28),PageBreak()]



    # ── SÉANCE M2-S2 ────────────────────────────────────────────────────────

    s.append(banner("FICHE SÉANCE 2","Semaine 3 — Les transports : lire un plan et un ticket",VERT_F))

    s+=[sp(8)]

    s.append(igrid([("Durée","2 heures"),

        ("Compétences","Lire un plan de réseau, identifier un arrêt, comprendre un ticket de transport"),

        ("Objectif","L'apprenant planifie un trajet simple et lit les informations d'un ticket"),

        ("Matériel","Plans de bus/métro locaux, tickets imprimés, photos de panneaux de gare")]))

    s+=[sp(8)]

    s.append(stitle("DÉROULEMENT DE LA SÉANCE",VERT_M))

    s+=[sp(6)]

    s.append(phases([

        ("10 min","Rituel","Quiz flash 5 mots santé de la séance précédente. Lecture du tableau des syllabes.","Flashcards, tableau",VERT_CL),

        ("20 min","Vocabulaire transport","Afficher les flashcards : bus, métro, arrêt, direction, terminus, correspondance. Syllabation + jeu de mime.","20 flashcards transport",BLANC),

        ("25 min","Le plan de réseau","Analyser le plan local : nommer les lignes (couleurs, numéros), repérer les arrêts-clés. 'Quel bus pour aller à la mairie ?'","Plans de bus/métro locaux",VERT_CL),

        ("20 min","Lire un ticket","Identifier sur un ticket : numéro de ligne, date, heure, zone, prix. Ticket valide ou périmé ?","Tickets imprimés (vrais ou fictifs)",BLANC),

        ("20 min","Trajet simulé","Binômes : planifier le trajet classe → hôpital le plus proche. Annoter le plan.","Plans individuels, stylos",VERT_CL),

        ("05 min","Défi maison","Photographier 3 panneaux dans les transports cette semaine.","Smartphone des apprenants",AMBER_CL),

    ]))

    s+=[sp(8)]

    s.append(actbox("3","Le trajet simulé","20 min",

        "Mettre en pratique la lecture du plan pour planifier un trajet de A à B.",

        "<b>Mise en situation</b> : 'Votre enfant a de la fièvre. Il est 14h. Vous êtes ici [pointer l'école]. "

        "Comment aller aux urgences de l'hôpital X le plus vite possible ?'<br/><br/>"

        "<b>Étape 1 (5 min)</b> : Chaque binôme observe le plan et cherche le trajet.<br/>"

        "<b>Étape 2 (8 min)</b> : Un représentant par binôme explique le trajet au groupe. "

        "Le formateur note les mots de direction utilisés au tableau.<br/>"

        "<b>Étape 3 (7 min)</b> : Comparaison des itinéraires. Quel est le plus rapide ? "

        "Pourquoi ? Discussion sur les correspondances.",

        "Plans de transports locaux A3 (1 par binôme), feutres de couleur pour tracer le chemin",

        TEAL,TEAL_CL))

    s.append(tipbox("Utilisez OBLIGATOIREMENT le réseau de transport de votre ville. "

        "Un plan abstrait n'a aucune valeur pour un adulte. Préparez des plans légèrement agrandis "

        "(A3) avec les arrêts importants pour les apprenants surlignés en jaune.",

        lbl="Ancrage local"))

    s+=[sp(6),ftxt(5,28),PageBreak()]



    # ── SÉANCE M2-S3 ────────────────────────────────────────────────────────

    s.append(banner("FICHE SÉANCE 3","Semaine 5 — Les commerces : lire une étiquette et les prix",VERT_F))

    s+=[sp(8)]

    s.append(igrid([("Durée","2 heures"),

        ("Compétences","Lire une étiquette de produit, comparer des prix, écrire une liste de courses"),

        ("Objectif","L'apprenant lit une étiquette, comprend un prix, rédige une liste de 6 articles"),

        ("Matériel","Vraies étiquettes de produits, tickets de caisse, fiches prix, ardoises")]))

    s+=[sp(8)]

    s.append(stitle("DÉROULEMENT DE LA SÉANCE",VERT_M))

    s+=[sp(6)]

    s.append(phases([

        ("10 min","Rituel","Lecture des syllabes Groupe 2 nouvellement introduites. 2 apprenants lisent chaque ligne.","Tableau syllabes",VERT_CL),

        ("15 min","Vocabulaire commerces","Flashcards : caisse, rayon, promotion, étiquette, ticket de caisse, date limite.","Flashcards",BLANC),

        ("25 min","Lire une étiquette","Analyser une vraie étiquette : nom du produit, poids, prix au kg, DLC, ingrédients. Que comprend-on ?","Étiquettes de produits (apportées)",VERT_CL),

        ("20 min","Comparer les prix","Exercice : 3 étiquettes de lait, 3 prix différents. Quel est le moins cher au litre ?","Étiquettes, calculatrice",BLANC),

        ("20 min","Ma liste de courses","Chaque apprenant rédige sa liste de 6 articles pour la semaine. Lecture à voix haute.","Fiche liste de courses, stylo",VERT_CL),

        ("10 min","Défi maison","Apporter une étiquette du produit préféré la semaine prochaine.","Sac plastique pour l'étiquette",AMBER_CL),

    ]))

    s+=[sp(8)]

    s.append(actbox("4","La chasse aux étiquettes","25 min",

        "Développer une lecture fonctionnelle en déchiffrant des étiquettes réelles de supermarché.",

        "<b>Préparation</b> : Demander aux apprenants d'apporter 2-3 étiquettes de produits de chez eux "

        "(ou les préparer à l'avance).<br/>"

        "<b>Étape 1 (5 min)</b> : Chaque apprenant présente ses étiquettes au groupe. "

        "Que reconnaît-on sans avoir appris ?<br/>"

        "<b>Étape 2 (12 min)</b> : Remplir une fiche : Nom du produit / Prix / Date limite / "

        "Fabriqué en... / Poids. Travail individuel puis correction collective.<br/>"

        "<b>Étape 3 (8 min)</b> : Jeu : 'Vrai ou faux ?' Le formateur énonce une information "

        "sur une étiquette. Les apprenants lèvent le pouce si vrai, le pouce baissé si faux.",

        "Étiquettes de produits (apportées par les apprenants + réserve formateur), fiche d'analyse",

        VERT_F,VERT_CL))

    s+=[sp(6),ftxt(6,28),PageBreak()]



    # ── SÉANCE M2-S4 ────────────────────────────────────────────────────────

    s.append(banner("FICHE SÉANCE 4","Semaine 7 — Le logement : lire une facture",VERT_F))

    s+=[sp(8)]

    s.append(igrid([("Durée","2 heures"),

        ("Compétences","Identifier les éléments d'une facture d'électricité ou d'eau, lire une quittance de loyer"),

        ("Objectif","L'apprenant comprend le montant à payer, la date limite et le mode de paiement"),

        ("Matériel","Factures fictives EDF/eau, quittance de loyer fictive, guide des abréviations, calculatrice")]))

    s+=[sp(8)]

    s.append(stitle("DÉROULEMENT DE LA SÉANCE",VERT_M))

    s+=[sp(6)]

    s.append(phases([

        ("10 min","Rituel","Nommer les pièces d'un appartement sur une image. Vocabulaire logement rapide.","Image appartement",VERT_CL),

        ("20 min","Vocabulaire facture","Mots clés : montant, échéance, kWh, TVA, TTC, compteur, IBAN. Définitions animées.","Flashcards logement",BLANC),

        ("25 min","La facture EDF","Analyser une facture fictive : qui l'a envoyée ? À qui ? Combien payer ? Quand ?","Factures fictives plastifiées",VERT_CL),

        ("20 min","Les abréviations","Décoder : kWh, TVA (20%), TTC, HT, IBAN, RIB, Réf client. Jeu d'association.","Tableau abréviations",BLANC),

        ("15 min","Payer la facture","Remplir un virement fictif pour payer la facture. Trouver l'IBAN du destinataire.","Bordereau virement vierge",VERT_CL),

        ("10 min","Bilan","Question : 'Si vous ne comprenez pas votre facture, que pouvez-vous faire ?' Discussion.","—",AMBER_CL),

    ]))

    s+=[sp(8)]

    s.append(actbox("5","Décoder ma facture","25 min",

        "Identifier les informations essentielles d'une facture réelle pour éviter les impayés.",

        "<b>Support</b> : Facture EDF fictive avec : nom, adresse, période, consommation kWh, montant TTC, "

        "date limite de paiement, IBAN pour paiement, numéro service client.<br/><br/>"

        "<b>Questions guidées (fiche exercice)</b> :<br/>"

        "1. Quel est le nom du client sur cette facture ?<br/>"

        "2. Quelle est la période concernée (du... au...) ?<br/>"

        "3. Combien faut-il payer exactement ?<br/>"

        "4. Avant quelle date faut-il payer ?<br/>"

        "5. Comment peut-on payer ? (plusieurs modes proposés)<br/>"

        "6. Quel numéro appeler en cas de problème ?<br/><br/>"

        "<b>Extension</b> : Calculer si la consommation a augmenté par rapport au mois précédent "

        "(2ème facture fournie pour comparaison).",

        "Factures fictives plastifiées A4, fiche de questions, calculatrice, feutres effaçables",

        AMBER,AMBER_CL))

    s.append(tipbox("Beaucoup d'apprenants ont peur des factures car ils n'ont jamais su les lire "

        "et ont eu des coupures d'électricité ou des dettes. Valorisez : 'Maintenant vous savez. "

        "Vous pouvez aider votre famille, vos voisins.' Ce savoir-faire a une vraie valeur sociale.",

        lbl="Valorisation",c=VERT_F,bg=VERT_CL))

    s+=[sp(6),ftxt(7,28),PageBreak()]



    # ── SÉANCE M2-S5 ────────────────────────────────────────────────────────

    s.append(banner("FICHE SÉANCE 5","Semaine 9 — L'école : le carnet de liaison",VERT_F))

    s+=[sp(8)]

    s.append(igrid([("Durée","2 heures"),

        ("Compétences","Lire un mot dans le carnet de liaison, comprendre une convocation scolaire"),

        ("Objectif","L'apprenant lit et comprend 3 types de messages scolaires et sait répondre à chacun"),

        ("Matériel","Carnets de liaison fictifs, modèle de mot d'absence, convocation fictive directeur")]))

    s+=[sp(8)]

    s.append(stitle("DÉROULEMENT DE LA SÉANCE",VERT_M))

    s+=[sp(6)]

    s.append(phases([

        ("10 min","Rituel","Tour de table : 'Avez-vous eu un message dans le carnet de liaison cette semaine ?'","—",VERT_CL),

        ("20 min","Vocabulaire école","Flashcards : instituteur, directeur, cantine, absence, autorisation, sortie, félicitations.","Flashcards école",BLANC),

        ("25 min","3 types de messages","Analyser : (1) absence injustifiée (2) invitation réunion parents (3) félicitations. Identifier le type et la réponse attendue.","Carnets fictifs plastifiés",VERT_CL),

        ("25 min","Écrire un mot d'absence","Rédiger un mot : Nom/prénom enfant, classe, date, raison, signature parent. Modèle au tableau.","Fiche modèle, feuilles lignées",BLANC),

        ("10 min","La convocation","Lire une convocation du directeur. Quand ? Pourquoi ? Comment se préparer ?","Convocation fictive",VERT_CL),

        ("10 min","Jeu de rôle","Simuler : la secrétaire de l'école appelle pour une absence. Que dire ?","Téléphones fictifs",AMBER_CL),

    ]))

    s+=[sp(8)]

    s.append(actbox("6","Les 3 messages du carnet","25 min",

        "Reconnaître le type d'un message scolaire et savoir quelle réponse est attendue.",

        "<b>Message 1 — Absence</b> : 'Votre enfant Kader a été absent le 10/03 sans justificatif. "

        "Merci de nous contacter.' → Que faire ? (Écrire un mot, appeler)<br/><br/>"

        "<b>Message 2 — Réunion</b> : 'Une réunion de parents d'élèves aura lieu le 20/03 à 18h "

        "en salle de classe. Votre présence est souhaitée.' → Que faire ? (Signer le carnet, venir)<br/><br/>"

        "<b>Message 3 — Félicitations</b> : 'Félicitations à Amina pour ses progrès en lecture !' "

        "→ Que faire ? (Montrer à l'enfant, répondre si envie)<br/><br/>"

        "<b>Exercice</b> : Pour chaque message, cocher la bonne réponse sur la fiche "

        "et écrire une réponse courte (1-2 phrases).",

        "Carnet de liaison fictif plastifié, fiche de réponses, modèles de mots",

        VERT_F,VERT_CL))

    s+=[sp(6),ftxt(8,28),PageBreak()]



    # ── SÉANCE M2-S6 : Bilan ─────────────────────────────────────────────────

    s.append(banner("FICHE SÉANCE 6","Semaine 11–12 — Révision et bilan du Module 2",VERT_F))

    s+=[sp(8)]

    s.append(igrid([("Durée","2 heures"),

        ("Objectifs","Consolider tous les acquis du Module 2, évaluer les progrès, préparer le Module 3"),

        ("Format","Ateliers tournants (4 ateliers de 20 min) + auto-évaluation + moment de célébration")]))

    s+=[sp(8)]

    s.append(stitle("LES 4 ATELIERS TOURNANTS",VERT_M))

    s+=[sp(6)]

    ateliers=[

        ("ATELIER A","Santé","Lire une ordonnance + relier médicament à posologie","Ordonnances, fiche exercice",VERT_CL),

        ("ATELIER B","Transports","Planifier un trajet sur le plan + lire un ticket","Plan local, tickets",BLEU_CL),

        ("ATELIER C","Commerces","Lire 3 étiquettes + trouver le prix le moins cher","Étiquettes, calculatrice",ORANGE_CL),

        ("ATELIER D","École / Logement","Lire un message du carnet + identifier infos d'une facture","Carnet fictif, facture",VIOLET_CL),

    ]

    at_data=[[Paragraph("<b>Atelier</b>",S(9,BLANC,"Helvetica-Bold")),

              Paragraph("<b>Thème</b>",S(9,BLANC,"Helvetica-Bold")),

              Paragraph("<b>Activité</b>",S(9,BLANC,"Helvetica-Bold")),

              Paragraph("<b>Matériel</b>",S(9,BLANC,"Helvetica-Bold"))]]

    for nom,theme,act,mat,bg in ateliers:

        at_data.append([Paragraph(f"<b>{nom}</b>",S(9,BLEU_N,"Helvetica-Bold")),

                        Paragraph(theme,S(9,VERT_F,"Helvetica-Bold")),

                        Paragraph(act,S(9,NOIR)),Paragraph(mat,S(8.5,GRIS_T,"Helvetica-Oblique"))])

    at_t=Table(at_data,colWidths=[2.5*cm,2.5*cm,CW*0.48,CW-2.5*cm-2.5*cm-CW*0.48])

    at_ts=TableStyle([("BACKGROUND",(0,0),(-1,0),BLEU_N),("GRID",(0,0),(-1,-1),0.5,GRIS_B),

        ("TOPPADDING",(0,0),(-1,-1),6),("BOTTOMPADDING",(0,0),(-1,-1),6),("LEFTPADDING",(0,0),(-1,-1),8),

        ("VALIGN",(0,0),(-1,-1),"MIDDLE")])

    for i,(_,_,_,_,bg) in enumerate(ateliers,1): at_ts.add("BACKGROUND",(0,i),(-1,i),bg)

    at_t.setStyle(at_ts); s.append(at_t)

    s+=[sp(8)]

    s.append(tipbox("Pour les ateliers tournants, formez des groupes de 3 maximum. "

        "Prévoyez 2 minutes de transition entre chaque atelier. Le formateur circule sans s'arrêter "

        "trop longtemps sur un groupe — l'autonomie est l'objectif !",lbl="Organisation"))

    s+=[sp(6),ftxt(9,28),PageBreak()]



    # ── FICHE APPRENANT 1 ──────────────────────────────────────────────────

    s.append(banner("FICHE APPRENANT N°1","Module 2 — La santé : je lis une ordonnance",BLEU_N))

    s+=[sp(8)]

    s.append(Paragraph("Nom : _________________________ Prénom : _________________________ Date : __________",S(10,NOIR)))

    s+=[sp(10)]

    s.append(stitle("EXERCICE 1 — Lis l'ordonnance et réponds aux questions",VERT_M))

    s+=[sp(6)]

    # Fausse ordonnance

    ordo=Table([

        [Paragraph("<b>Dr. BENALI Fatima</b> — Médecin généraliste<br/>47 rue de la Paix — 75001 Paris",

                   S(9,BLEU_N,"Helvetica-Bold",ld=13)),

         Paragraph("Paris, le 22 avril 2026",S(9,GRIS_T,al=TA_RIGHT))],

        [Paragraph("Patient : __________________________ — Né(e) le : ______________",""),

         ""],

        [Paragraph("<b>DOLIPRANE 1000mg</b>",S(10,colors.HexColor("#7F1D1D"),"Helvetica-Bold")),""],

        [Paragraph("Prendre 1 comprimé toutes les 6 heures si douleur ou fièvre.<br/>"

                   "Ne pas dépasser 4 comprimés par jour. Ne pas prendre à jeun.",

                   S(9,NOIR,ld=13)),""],

        [Paragraph("<b>AMOXICILLINE 500mg</b>",S(10,colors.HexColor("#7F1D1D"),"Helvetica-Bold")),""],

        [Paragraph("Prendre 1 gélule matin, midi et soir pendant 7 jours.<br/>"

                   "Terminer le traitement même si vous vous sentez mieux.",S(9,NOIR,ld=13)),""],

        [Paragraph("Renouvellement : <b>NON</b>",S(8.5,GRIS_T)),

         Paragraph("Signature : __________________",S(8.5,GRIS_T,al=TA_RIGHT))],

    ],colWidths=[CW*0.62,CW*0.38])

    ordo.setStyle(TableStyle([

        ("SPAN",(0,1),(1,1)),("SPAN",(0,2),(1,2)),("SPAN",(0,3),(1,3)),

        ("SPAN",(0,4),(1,4)),("SPAN",(0,5),(1,5)),

        ("BOX",(0,0),(-1,-1),1.5,GRIS_B),

        ("BACKGROUND",(0,0),(-1,0),BLEU_CL),

        ("BACKGROUND",(0,2),(-1,2),colors.HexColor("#FEF2F2")),

        ("BACKGROUND",(0,4),(-1,4),colors.HexColor("#FEF2F2")),

        ("TOPPADDING",(0,0),(-1,-1),6),("BOTTOMPADDING",(0,0),(-1,-1),6),("LEFTPADDING",(0,0),(-1,-1),10),

        ("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

    s.append(ordo); s+=[sp(8)]

    for q in ["1. Quel est le nom du médecin ? ___________________________________________",

              "2. Combien de médicaments y a-t-il sur cette ordonnance ? _________________",

              "3. Combien de fois par jour prend-on le Doliprane ? _______________________",

              "4. Pendant combien de jours prend-on l'Amoxicilline ? ____________________",

              "5. Peut-on renouveler cette ordonnance ? _________________________________"]:

        s.append(Paragraph(q,S(10,NOIR,ld=22,spaceAfter=4)))

    s+=[sp(8)]

    s.append(stitle("EXERCICE 2 — Relie le mot à sa définition",VERT_M))

    s+=[sp(6)]

    relier=[

        ("Ordonnance","Magasin où on achète les médicaments"),

        ("Posologie","Papier du médecin pour acheter un médicament"),

        ("Pharmacie","Instructions sur la façon de prendre un médicament"),

        ("Comprimé","Petite pastille solide à avaler — un médicament"),

        ("Renouvellement","Possibilité de racheter le médicament une deuxième fois"),

    ]

    r_data=[]

    for mot,defn in relier:

        r_data.append([Paragraph(f"<b>{mot}</b>",S(10,VERT_F,"Helvetica-Bold")),

                       Paragraph("• — — — — — — — — — — •",S(9,GRIS_T,al=TA_CENTER)),

                       Paragraph(defn,S(9.5,NOIR))])

    rt=Table(r_data,colWidths=[3.5*cm,(CW-3.5*cm)*0.2,(CW-3.5*cm)*0.8])

    rt.setStyle(TableStyle([("ROWBACKGROUNDS",(0,0),(-1,-1),[BLANC,VERT_CL]),

        ("TOPPADDING",(0,0),(-1,-1),7),("BOTTOMPADDING",(0,0),(-1,-1),7),("LEFTPADDING",(0,0),(-1,-1),8),

        ("GRID",(0,0),(-1,-1),0.3,GRIS_B),("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

    s.append(rt)

    s+=[sp(5),ftxt(10,28),PageBreak()]



    # ── FICHE APPRENANT 2 ──────────────────────────────────────────────────

    s.append(banner("FICHE APPRENANT N°2","Module 2 — Les transports : lire un ticket et un plan",BLEU_N))

    s+=[sp(8)]

    s.append(Paragraph("Nom : _________________________ Prénom : _________________________ Date : __________",S(10,NOIR)))

    s+=[sp(10)]

    s.append(stitle("EXERCICE 1 — Lis ce ticket et réponds aux questions",BLEU_V))

    s+=[sp(6)]

    ticket=Table([

        [Paragraph("<b>RATP</b>",S(14,BLEU_N,"Helvetica-Bold",TA_CENTER)),

         Paragraph("<b>T+ TICKET</b>",S(12,BLEU_V,"Helvetica-Bold",TA_CENTER))],

        [Paragraph("Ligne : <b>12</b>",S(10,NOIR)),

         Paragraph("Direction : <b>Mairie d'Issy</b>",S(10,NOIR))],

        [Paragraph("Date : <b>22/04/2026</b>",S(10,NOIR)),

         Paragraph("Heure : <b>09h14</b>",S(10,NOIR))],

        [Paragraph("Zone : <b>1–2</b>",S(10,NOIR)),

         Paragraph("Prix : <b>2,15 €</b>",S(10,BLEU_V,"Helvetica-Bold"))],

        [Paragraph("Valable 1h30 à partir du compostage",S(8.5,GRIS_T,"Helvetica-Oblique",TA_CENTER)),""],

    ],colWidths=[CW*0.45,CW*0.55])

    ticket.setStyle(TableStyle([

        ("SPAN",(0,0),(1,0)),("SPAN",(0,4),(1,4)),

        ("BOX",(0,0),(-1,-1),2,BLEU_V),

        ("BACKGROUND",(0,0),(-1,0),BLEU_CL),

        ("BACKGROUND",(0,4),(-1,4),GRIS_F),

        ("GRID",(0,1),(-1,3),0.5,GRIS_B),

        ("TOPPADDING",(0,0),(-1,-1),7),("BOTTOMPADDING",(0,0),(-1,-1),7),("LEFTPADDING",(0,0),(-1,-1),12),

        ("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

    t_wrap=Table([[ticket]],colWidths=[CW*0.55])

    t_wrap.setStyle(TableStyle([("ALIGN",(0,0),(-1,-1),"CENTER")]))

    s.append(t_wrap); s+=[sp(6)]

    for q in ["1. Sur quelle ligne voyage-t-on ? _____________________________________",

              "2. Combien coûte ce ticket ? __________________________________________",

              "3. Jusqu'à quelle heure ce ticket est-il valable ? (il a été composté à 09h14) : ______",

              "4. Dans quelle direction va ce bus ? ___________________________________"]:

        s.append(Paragraph(q,S(10,NOIR,ld=22,spaceAfter=4)))

    s+=[sp(8)]

    s.append(stitle("EXERCICE 2 — Lis les panneaux et explique ce qu'ils veulent dire",BLEU_V))

    s+=[sp(6)]

    panneaux=[("SORTIE","→"),("COMPOSEZ VOTRE TITRE","→"),("PROCHAINS DÉPARTS","→"),("CORRESPONDANCE","→")]

    pan_data=[]

    for panneau,fleche in panneaux:

        pan_data.append([

            Table([[Paragraph(panneau,S(10,BLANC,"Helvetica-Bold",TA_CENTER))]],

                  colWidths=[5*cm],rowHeights=[1.2*cm]).setStyle(TableStyle([

                      ("BACKGROUND",(0,0),(-1,-1),BLEU_N),("VALIGN",(0,0),(-1,-1),"MIDDLE")])) or "",

            Paragraph(fleche,S(14,GRIS_T,al=TA_CENTER)),

            Paragraph("___________________________________________",S(10,NOIR))

        ])

    # rebuild properly

    pan_rows=[]

    for panneau,_ in panneaux:

        cell=Table([[Paragraph(panneau,S(10,BLANC,"Helvetica-Bold",TA_CENTER))]],

                   colWidths=[5*cm],rowHeights=[1.2*cm])

        cell.setStyle(TableStyle([("BACKGROUND",(0,0),(-1,-1),BLEU_N),("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

        pan_rows.append([cell,Paragraph("→",S(14,GRIS_T,al=TA_CENTER)),

                         Paragraph("___________________________________________",S(10,NOIR))])

    pan_t=Table(pan_rows,colWidths=[5.2*cm,1.5*cm,CW-6.7*cm])

    pan_t.setStyle(TableStyle([("TOPPADDING",(0,0),(-1,-1),5),("BOTTOMPADDING",(0,0),(-1,-1),5),

        ("LEFTPADDING",(0,0),(-1,-1),8),("ROWBACKGROUNDS",(0,0),(-1,-1),[BLANC,BLEU_CL])]))

    s.append(pan_t)

    s+=[sp(5),ftxt(11,28),PageBreak()]



    # ── FICHE APPRENANT 3 ──────────────────────────────────────────────────

    s.append(banner("FICHE APPRENANT N°3","Module 2 — Les commerces : lire une étiquette",BLEU_N))

    s+=[sp(8)]

    s.append(Paragraph("Nom : _________________________ Prénom : _________________________ Date : __________",S(10,NOIR)))

    s+=[sp(10)]

    s.append(stitle("EXERCICE 1 — Analyse cette étiquette de produit",ORANGE))

    s+=[sp(6)]

    etiq=Table([

        [Paragraph("<b>LAIT DEMI-ÉCRÉMÉ</b>",S(13,BLEU_N,"Helvetica-Bold",TA_CENTER)),""],

        [Paragraph("Marque : <b>LACTEL</b>",S(10,NOIR)),

         Paragraph("Poids net : <b>1 litre</b>",S(10,NOIR))],

        [Paragraph("Prix : <b>1,29 €</b>",S(12,ORANGE,"Helvetica-Bold")),

         Paragraph("Prix au litre : <b>1,29 €</b>",S(10,NOIR))],

        [Paragraph("<b>À consommer avant le : 05/05/2026</b>",S(10,colors.HexColor("#7F1D1D"),"Helvetica-Bold")),""],

        [Paragraph("Conservez au réfrigérateur après ouverture.",S(8.5,GRIS_T,"Helvetica-Oblique",TA_CENTER)),""],

    ],colWidths=[CW*0.5,CW*0.5])

    etiq.setStyle(TableStyle([

        ("SPAN",(0,0),(1,0)),("SPAN",(0,3),(1,3)),("SPAN",(0,4),(1,4)),

        ("BOX",(0,0),(-1,-1),1.5,ORANGE),

        ("BACKGROUND",(0,0),(-1,0),ORANGE_CL),

        ("BACKGROUND",(0,3),(-1,3),colors.HexColor("#FEF2F2")),

        ("GRID",(0,1),(-1,2),0.5,GRIS_B),

        ("TOPPADDING",(0,0),(-1,-1),7),("BOTTOMPADDING",(0,0),(-1,-1),7),("LEFTPADDING",(0,0),(-1,-1),12),

        ("VALIGN",(0,0),(-1,-1),"MIDDLE")]))

    etiq_wrap=Table([[etiq]],colWidths=[CW*0.65])

    etiq_wrap.setStyle(TableStyle([("ALIGN",(0,0),(-1,-1),"CENTER")]))

    s.append(etiq_wrap); s+=[sp(6)]

    for q in ["1. Quel est le nom de ce produit ? ____________________________________",

              "2. Combien coûte-t-il ? _______________________________________________",

              "3. Peut-on encore acheter ce produit le 10 mai 2026 ? Pourquoi ? ______",

              "   _____________________________________________________________________",

              "4. Où faut-il le mettre après ouverture ? ______________________________"]:

        s.append(Paragraph(q,S(10,NOIR,ld=22,spaceAfter=2)))

    s+=[sp(8)]

    s.append(stitle("EXERCICE 2 — Écris ta liste de courses pour la semaine",ORANGE))

    s+=[sp(5)]

    s.append(Paragraph("Écris 6 aliments ou produits dont tu as besoin cette semaine :",S(9.5,NOIR)))

    s+=[sp(5)]

    liste=Table([[Paragraph(f"<b>{i}.</b>",S(12,ORANGE,"Helvetica-Bold",TA_CENTER)),""]

                 for i in range(1,7)],

                colWidths=[1.2*cm,CW-1.2*cm],rowHeights=[1.8*cm]*6)

    liste.setStyle(TableStyle([("GRID",(0,0),(-1,-1),0.5,GRIS_B),

        ("BACKGROUND",(0,0),(0,-1),ORANGE_CL),("BACKGROUND",(1,0),(1,-1),GRIS_F),

        ("VALIGN",(0,0),(-1,-1),"MIDDLE"),("LEFTPADDING",(0,0),(-1,-1),8)]))

    s.append(liste)

    s+=[sp(5),ftxt(12,28),PageBreak()]



    # ── FICHE APPRENANT 4 — Mot d'absence ─────────────────────────────────

    s.append(banner("FICHE APPRENANT N°4","Module 2 — L'école : je lis le carnet et j'écris un mot",BLEU_N))

    s+=[sp(8)]

    s.append(Paragraph("Nom : _________________________ Prénom : _________________________ Date : __________",S(10,NOIR)))

    s+=[sp(10)]

    s.append(stitle("EXERCICE 1 — Lis ce message du carnet de liaison",VERT_M))

    s+=[sp(6)]

    msg=Table([[Paragraph(

        "Bonjour,<br/><br/>"

        "Votre enfant <b>Lamine DIALLO</b> — classe de CE1 — n'était pas présent à l'école "

        "le <b>lundi 20 avril 2026</b> sans justificatif.<br/><br/>"

        "Merci de nous faire parvenir un mot d'absence dès que possible.<br/><br/>"

        "Cordialement,<br/>"

        "<b>Mme DUPONT</b> — Directrice",

        S(10,NOIR,ld=16))]],colWidths=[CW])

    msg.setStyle(TableStyle([("BOX",(0,0),(-1,-1),1.5,VERT_M),

        ("BACKGROUND",(0,0),(-1,-1),VERT_CL),

        ("TOPPADDING",(0,0),(-1,-1),12),("BOTTOMPADDING",(0,0),(-1,-1),12),("LEFTPADDING",(0,0),(-1,-1),14)]))

    s.append(msg); s+=[sp(6)]

    for q in ["1. Qui a écrit ce message ? ____________________________________________",

              "2. Quel est le nom de l'enfant absent ? ________________________________",

              "3. Quel jour était-il absent ? _________________________________________",

              "4. Que doit faire le parent ? __________________________________________"]:

        s.append(Paragraph(q,S(10,NOIR,ld=22,spaceAfter=4)))

    s+=[sp(8)]

    s.append(stitle("EXERCICE 2 — Écris le mot d'absence pour l'école",VERT_M))

    s+=[sp(5)]

    s.append(Paragraph("Utilise le modèle ci-dessous. Remplis les cases vides :",S(9.5,NOIR)))

    s+=[sp(5)]

    mot_abs=Table([

        [Paragraph("Madame la Directrice,",S(10,NOIR,ld=18))],

        [Paragraph("Je vous informe que mon enfant _____________________________ (prénom et nom)<br/>"

                   "élève en classe de _____________ était absent(e) le _______________________<br/>"

                   "pour la raison suivante : _______________________________________________<br/>"

                   "____________________________________________________________________",

                   S(10,NOIR,ld=22))],

        [Paragraph("Veuillez agréer, Madame, l'expression de mes salutations respectueuses.",S(10,NOIR,ld=18))],

        [Paragraph("Fait à Paris, le ________________________",S(10,NOIR,ld=18))],

        [Paragraph("Signature du parent : ",S(10,NOIR,ld=30))],

    ],colWidths=[CW])

    mot_abs.setStyle(TableStyle([("BOX",(0,0),(-1,-1),1.5,VERT_M),

        ("LINEBELOW",(0,0),(-1,-1),0.3,GRIS_B),

        ("BACKGROUND",(0,0),(-1,-1),GRIS_F),

        ("TOPPADDING",(0,0),(-1,-1),10),("BOTTOMPADDING",(0,0),(-1,-1),10),("LEFTPADDING",(0,0),(-1,-1),14)]))

    s.append(mot_abs)

    s+=[sp(5),ftxt(13,28),PageBreak()]



    # ── AUTO-ÉVALUATION MODULE 2 ────────────────────────────────────────────

    s.append(banner("AUTO-ÉVALUATION","Module 2 — Ce que je sais faire maintenant",VERT_F))

    s+=[sp(8)]

    s.append(Paragraph("Nom : _________________________ Date : __________",S(10,NOIR))); s+=[sp(8)]

    eval_items=[

        ("Je lis les mots : médecin, pharmacie, hôpital, ordonnance","Santé"),

        ("Je comprends une ordonnance simple (médicament + posologie)","Santé"),

        ("Je lis le nom d'un arrêt de bus sur un plan","Transports"),

        ("Je comprends les informations d'un ticket de bus","Transports"),

        ("Je lis le prix et la date limite sur une étiquette de produit","Commerces"),

        ("Je peux écrire une liste de courses de 6 articles","Commerces"),

        ("Je comprends un message dans le carnet de liaison","École"),

        ("Je sais écrire un mot d'absence pour l'école","École"),

        ("Je lis le montant à payer sur une facture","Logement"),

        ("Je connais le sens de : TVA, TTC, IBAN, kWh","Logement"),

    ]

    ev_data=[[Paragraph(h,S(9,BLANC,"Helvetica-Bold"))

              for h in ["Compétence","Domaine","Pas encore ○","En cours ○","Je sais faire ! ○"]]]

    for comp,dom in eval_items:

        ev_data.append([Paragraph(comp,S(9,NOIR)),Paragraph(dom,S(9,VERT_F,"Helvetica-Bold")),

                        Paragraph("○",S(13,ROSE,al=TA_CENTER)),

                        Paragraph("○",S(13,AMBER,al=TA_CENTER)),

                        Paragraph("○",S(13,VERT_F,al=TA_CENTER))])

    ev_t=Table(ev_data,colWidths=[CW*0.45,CW*0.17,CW*0.13,CW*0.13,CW*0.12])

    ev_ts=TableStyle([("BACKGROUND",(0,0),(-1,0),VERT_F),("GRID",(0,0),(-1,-1),0.5,GRIS_B),

        ("ALIGN",(2,0),(-1,-1),"CENTER"),("ROWBACKGROUNDS",(0,1),(-1,-1),[BLANC,VERT_CL]),

        ("TOPPADDING",(0,0),(-1,-1),6),("BOTTOMPADDING",(0,0),(-1,-1),6),("LEFTPADDING",(0,0),(-1,-1),8)])

    ev_t.setStyle(ev_ts); s.append(ev_t)

    s+=[sp(8)]

    s.append(stitle("Ma plus grande fierté de ce module",VERT_M)); s+=[sp(5)]

    s.append(wlines(3,h=2*cm))

    s+=[sp(6),ftxt(14,28)]



    doc.build(s)

    print("✅ Module 2 généré")



build("/mnt/user-data/outputs/Module2_Je_Lis_Des_Mots.pdf")
