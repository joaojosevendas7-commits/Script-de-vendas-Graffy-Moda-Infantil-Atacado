from reportlab.lib.pagesizes import A4
from reportlab.lib import colors
from reportlab.lib.units import mm
from reportlab.platypus import (
    SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle,
    HRFlowable, KeepTogether, PageBreak
)
from reportlab.lib.styles import ParagraphStyle
from reportlab.lib.enums import TA_LEFT, TA_CENTER, TA_RIGHT
from reportlab.platypus import Flowable

W, H = A4

# ── Colors ──────────────────────────────────────────────────────────────
TEAL       = colors.HexColor("#0F6E56")
TEAL_LIGHT = colors.HexColor("#E1F5EE")
TEAL_MID   = colors.HexColor("#5DCAA5")
CORAL      = colors.HexColor("#993C1D")
CORAL_LIGHT= colors.HexColor("#FAECE7")
AMBER      = colors.HexColor("#854F0B")
AMBER_LIGHT= colors.HexColor("#FAEEDA")
BLUE       = colors.HexColor("#185FA5")
BLUE_LIGHT = colors.HexColor("#E6F1FB")
PURPLE     = colors.HexColor("#3C3489")
PURPLE_LIGHT=colors.HexColor("#EEEDFE")
GRAY_BG    = colors.HexColor("#F7F6F3")
GRAY_LINE  = colors.HexColor("#E0DED8")
TEXT_MAIN  = colors.HexColor("#1A1A18")
TEXT_SEC   = colors.HexColor("#5F5E5A")
WHITE      = colors.white

# ── Styles ───────────────────────────────────────────────────────────────
def S(name, **kw):
    base = dict(fontName="Helvetica", fontSize=10, leading=15,
                textColor=TEXT_MAIN, spaceAfter=0, spaceBefore=0)
    base.update(kw)
    return ParagraphStyle(name, **base)

sTitle     = S("title",   fontName="Helvetica-Bold", fontSize=22, leading=28, textColor=TEAL, spaceAfter=2)
sSubtitle  = S("sub",     fontSize=11, textColor=TEXT_SEC, spaceAfter=6)
sSection   = S("sec",     fontName="Helvetica-Bold", fontSize=14, leading=18, textColor=TEXT_MAIN, spaceBefore=6, spaceAfter=4)
sStepLabel = S("slbl",    fontName="Helvetica-Bold", fontSize=8,  textColor=TEXT_SEC, spaceAfter=1)
sBody      = S("body",    fontSize=9.5, leading=15, textColor=TEXT_MAIN, spaceAfter=3)
sBodySec   = S("bsec",    fontSize=9,  leading=14, textColor=TEXT_SEC)
sTip       = S("tip",     fontSize=8.5,leading=13, textColor=TEAL)
sBadge     = S("badge",   fontName="Helvetica-Bold", fontSize=8, textColor=TEAL)
sWhite     = S("wh",      fontName="Helvetica-Bold", fontSize=10, textColor=WHITE)
sWhiteSm   = S("whsm",   fontSize=8.5, textColor=WHITE, leading=13)
sObjTitle  = S("otit",    fontName="Helvetica-Bold", fontSize=10, textColor=TEXT_MAIN, spaceAfter=2)
sObjTag    = S("otag",    fontName="Helvetica-Bold", fontSize=7.5)
sStepNum   = S("snum",    fontName="Helvetica-Bold", fontSize=9, leading=13)

# ── Custom Flowables ─────────────────────────────────────────────────────
class ColorRect(Flowable):
    def __init__(self, w, h, fill, radius=6):
        self.w, self.h, self.fill, self.radius = w, h, fill, radius
    def wrap(self, *a): return self.w, self.h
    def draw(self):
        self.canv.setFillColor(self.fill)
        self.canv.roundRect(0, 0, self.w, self.h, self.radius, fill=1, stroke=0)

class HLine(Flowable):
    def __init__(self, color=GRAY_LINE, thickness=0.5):
        self.color, self.thickness = color, thickness
    def wrap(self, aw, ah): self.w = aw; return aw, self.thickness + 2
    def draw(self):
        self.canv.setStrokeColor(self.color)
        self.canv.setLineWidth(self.thickness)
        self.canv.line(0, 0, self.w, 0)

def card_table(rows, bg=WHITE, border=GRAY_LINE, radius=6, col_widths=None):
    cw = col_widths or [W - 40*mm]
    t = Table(rows, colWidths=cw)
    t.setStyle(TableStyle([
        ("BACKGROUND", (0,0), (-1,-1), bg),
        ("ROUNDEDCORNERS", [radius]),
        ("BOX", (0,0), (-1,-1), 0.5, border),
        ("LEFTPADDING", (0,0), (-1,-1), 12),
        ("RIGHTPADDING", (0,0), (-1,-1), 12),
        ("TOPPADDING", (0,0), (-1,-1), 10),
        ("BOTTOMPADDING", (0,0), (-1,-1), 10),
        ("VALIGN", (0,0), (-1,-1), "TOP"),
    ]))
    return t

def badge_pill(text, fg, bg):
    return Table([[Paragraph(text, S("bp", fontName="Helvetica-Bold", fontSize=7.5, textColor=fg))]],
                 colWidths=[None],
                 style=[("BACKGROUND",(0,0),(-1,-1),bg),
                        ("ROUNDEDCORNERS",[4]),
                        ("LEFTPADDING",(0,0),(-1,-1),7),
                        ("RIGHTPADDING",(0,0),(-1,-1),7),
                        ("TOPPADDING",(0,0),(-1,-1),3),
                        ("BOTTOMPADDING",(0,0),(-1,-1),3)])

def step_row(num, num_fg, num_bg, label, text, cw):
    num_cell = Table([[Paragraph(str(num), S("sn", fontName="Helvetica-Bold", fontSize=8, textColor=num_fg, alignment=TA_CENTER))]],
                     colWidths=[16],
                     style=[("BACKGROUND",(0,0),(-1,-1),num_bg),
                            ("ROUNDEDCORNERS",[8]),
                            ("LEFTPADDING",(0,0),(-1,-1),0),
                            ("RIGHTPADDING",(0,0),(-1,-1),0),
                            ("TOPPADDING",(0,0),(-1,-1),3),
                            ("BOTTOMPADDING",(0,0),(-1,-1),3),
                            ("ALIGN",(0,0),(-1,-1),"CENTER")])
    content = [Paragraph(label, S("sl", fontName="Helvetica-Bold", fontSize=7.5, textColor=TEXT_SEC, spaceAfter=2)),
               Paragraph(text, sBody)]
    return Table([[num_cell, content]], colWidths=[22, cw-22],
                 style=[("VALIGN",(0,0),(-1,-1),"TOP"),
                        ("LEFTPADDING",(0,0),(-1,-1),0),
                        ("RIGHTPADDING",(0,0),(-1,-1),0),
                        ("TOPPADDING",(0,0),(-1,-1),0),
                        ("BOTTOMPADDING",(0,0),(-1,-1),4)])

def tip_box(text, cw):
    return Table([[Paragraph("💡 " + text, sTip)]],
                 colWidths=[cw],
                 style=[("BACKGROUND",(0,0),(-1,-1),TEAL_LIGHT),
                        ("ROUNDEDCORNERS",[5]),
                        ("LEFTPADDING",(0,0),(-1,-1),10),
                        ("RIGHTPADDING",(0,0),(-1,-1),10),
                        ("TOPPADDING",(0,0),(-1,-1),7),
                        ("BOTTOMPADDING",(0,0),(-1,-1),7)])

def section_header(num, title, color_fg, color_bg, cw):
    badge = Table([[Paragraph(f"Etapa {num}", S("b", fontName="Helvetica-Bold", fontSize=7.5, textColor=color_fg))]],
                  colWidths=[None],
                  style=[("BACKGROUND",(0,0),(-1,-1),color_bg),
                         ("ROUNDEDCORNERS",[4]),
                         ("LEFTPADDING",(0,0),(-1,-1),7),
                         ("RIGHTPADDING",(0,0),(-1,-1),7),
                         ("TOPPADDING",(0,0),(-1,-1),2),
                         ("BOTTOMPADDING",(0,0),(-1,-1),2)])
    return Table([[badge, Paragraph(title, S("sh", fontName="Helvetica-Bold", fontSize=10.5, textColor=TEXT_MAIN))]],
                 colWidths=[55, cw-55],
                 style=[("VALIGN",(0,0),(-1,-1),"MIDDLE"),
                        ("LEFTPADDING",(0,0),(-1,-1),0),
                        ("RIGHTPADDING",(0,0),(-1,-1),0),
                        ("TOPPADDING",(0,0),(-1,-1),0),
                        ("BOTTOMPADDING",(0,0),(-1,-1),0)])

def msg_box(text, cw):
    return Table([[Paragraph(text, S("mb", fontSize=9, leading=14, textColor=TEXT_MAIN))]],
                 colWidths=[cw],
                 style=[("BACKGROUND",(0,0),(-1,-1),GRAY_BG),
                        ("ROUNDEDCORNERS",[5]),
                        ("LEFTPADDING",(0,0),(-1,-1),11),
                        ("RIGHTPADDING",(0,0),(-1,-1),11),
                        ("TOPPADDING",(0,0),(-1,-1),8),
                        ("BOTTOMPADDING",(0,0),(-1,-1),8)])

# ── Build ─────────────────────────────────────────────────────────────────
CW = W - 40*mm  # content width

def build_pdf(path):
    doc = SimpleDocTemplate(path, pagesize=A4,
                            leftMargin=20*mm, rightMargin=20*mm,
                            topMargin=18*mm, bottomMargin=18*mm)
    story = []

    # ── COVER HEADER ──────────────────────────────────────────────────────
    header_data = [[
        Paragraph("Graffy Moda Infantil", S("hb", fontName="Helvetica-Bold", fontSize=20, textColor=WHITE, spaceAfter=2)),
        ""
    ],[
        Paragraph("Painel Comercial · WhatsApp que Vende", S("hs", fontSize=11, textColor=WHITE, leading=16)),
        ""
    ]]
    header = Table(header_data, colWidths=[CW*0.75, CW*0.25],
                   style=[("BACKGROUND",(0,0),(-1,-1),TEAL),
                          ("ROUNDEDCORNERS",[8]),
                          ("LEFTPADDING",(0,0),(-1,-1),18),
                          ("RIGHTPADDING",(0,0),(-1,-1),18),
                          ("TOPPADDING",(0,0),(0,0),18),
                          ("BOTTOMPADDING",(0,0),(0,0),2),
                          ("TOPPADDING",(0,1),(0,1),0),
                          ("BOTTOMPADDING",(0,1),(0,1),18),
                          ("VALIGN",(0,0),(-1,-1),"TOP")])
    story += [header, Spacer(1, 8*mm)]

    # ── INTRO ─────────────────────────────────────────────────────────────
    intro = card_table([[Paragraph(
        "Este painel reúne os scripts comerciais, o guia de objeções e o fluxo de condução "
        "desenvolvidos especialmente para a Tatiana conduzir as conversas no WhatsApp e "
        "converter o alto volume de leads em pedidos recorrentes.", sBody)]],
        bg=GRAY_BG, border=GRAY_LINE, col_widths=[CW])
    story += [intro, Spacer(1, 6*mm)]

    # ══════════════════════════════════════════════════════════════════════
    # PARTE 1 — SCRIPTS
    # ══════════════════════════════════════════════════════════════════════
    story += [Paragraph("Parte 1 · Scripts Comerciais", sSection), HLine(), Spacer(1, 4*mm)]

    scripts = [
        (1, "Primeiro contato — abertura", TEAL, TEAL_LIGHT,
         "Mensagem de abertura",
         "Oii! Tudo bem? 😊\n\nVi que você entrou em contato com a Graffy Moda Infantil. "
         "Trabalho com atacado de moda infantil com foco em lojistas que querem giro rápido e margens reais.\n\n"
         "Antes de te passar qualquer informação, me conta: você já tem loja física, vende online ou está começando agora?",
         "Nunca comece falando de preço. A pergunta de qualificação filtra a lojista e cria engajamento antes de qualquer proposta."),

        (2, "Qualificação e geração de valor", BLUE, BLUE_LIGHT,
         "Após resposta da lojista",
         "Que ótimo! Então você já sabe o quanto uma coleção certa faz diferença no giro né?\n\n"
         "Aqui na Graffy a gente trabalha diferente: as peças são pensadas pra vender rápido — modelagem que agrada mãe e criança, "
         "acabamento que não devolve e estampas que estão em alta.\n\n"
         "Me fala: quais faixas etárias você atende? E você tem preferência por algum estilo — básico, temático, fashion?",
         "Crie valor antes de revelar preço. Mostre que você entende o negócio da lojista — isso diferencia da concorrência que só manda tabela."),

        (3, "Apresentação da proposta", AMBER, AMBER_LIGHT,
         "Apresentando o produto e valor",
         "Perfeito, então tenho algumas peças que vão fazer sentido pra sua loja.\n\n"
         "[Aqui você envia 2 a 3 fotos das peças mais adequadas ao perfil dela]\n\n"
         "Essas peças têm saído muito bem — o retorno das lojistas é que vendem na primeira semana de vitrine. "
         "O conjunto aqui, por exemplo, sai no atacado por R$ XX a peça no kit mínimo de X unidades.\n\n"
         "O que você acha? Faz sentido pra sua loja?",
         "Ancore o preço com um resultado: 'vende na primeira semana' transforma o custo em investimento, não gasto."),

        (4, "Fechamento do pedido", CORAL, CORAL_LIGHT,
         "Conduzindo para a decisão",
         "Ótimo! Então vamos montar o seu pedido? 🛍️\n\n"
         "Você prefere começar com o kit de X peças ou já montar uma grade maior pra garantir variedade? "
         "Muitas lojistas preferem a grade maior porque evita ruptura na vitrine — e quando falta, a concorrência vende no seu lugar né.\n\n"
         "Me passa seu nome completo e CEP que eu já monto o pedido e te envio o resuminho pra confirmar.",
         "Fechamento por alternativa: ofereça duas opções, nunca 'quer comprar ou não'. Isso mantém a decisão dentro do campo favorável."),

        (5, "Follow-up — lead que sumiu", PURPLE, PURPLE_LIGHT,
         "24–48h após sem resposta",
         "Oi [nome]! Tudo bem?\n\n"
         "Deixa eu te mandar aqui uma novidade que chegou hoje — acho que vai combinar muito com o que você me disse sobre sua loja. 👇\n\n"
         "[foto da peça nova ou mais vendida]\n\n"
         "Essa aqui saiu rapidinho com as lojistas que pediram essa semana. Ainda tenho estoque disponível — quer que eu reserve pra você?",
         "Follow-up com novidade ou escassez reativa o interesse sem parecer desesperado. Nunca mande 'Viu minha mensagem?' — isso afasta."),
    ]

    for num, title, fg, bg, msg_label, msg_text, tip_text in scripts:
        items = [
            section_header(num, title, fg, bg, CW - 24),
            Spacer(1, 5),
            Paragraph(msg_label.upper(), S("ml", fontSize=8, fontName="Helvetica-Bold", textColor=TEXT_SEC)),
            Spacer(1, 3),
            msg_box(msg_text.replace("\n", "<br/>"), CW - 24),
            Spacer(1, 5),
            tip_box(tip_text, CW - 24),
        ]
        block = Table([[items]], colWidths=[CW],
                      style=[("BACKGROUND",(0,0),(-1,-1),WHITE),
                             ("ROUNDEDCORNERS",[7]),
                             ("BOX",(0,0),(-1,-1),0.5,GRAY_LINE),
                             ("LEFTPADDING",(0,0),(-1,-1),12),
                             ("RIGHTPADDING",(0,0),(-1,-1),12),
                             ("TOPPADDING",(0,0),(-1,-1),12),
                             ("BOTTOMPADDING",(0,0),(-1,-1),12)])
        story += [KeepTogether(block), Spacer(1, 5*mm)]

    # ══════════════════════════════════════════════════════════════════════
    # PARTE 2 — OBJEÇÕES
    # ══════════════════════════════════════════════════════════════════════
    story += [PageBreak(),
              Paragraph("Parte 2 · Guia de Objeções", sSection), HLine(), Spacer(1, 4*mm)]

    objecoes = [
        ("\"Tá caro\" / \"Achei mais barato em outro lugar\"", "Preço", CORAL, CORAL_LIGHT, [
            (TEAL, TEAL_LIGHT, "1", "Valide sem concordar", "Entendo! O preço importa sim. Mas posso te perguntar uma coisa?"),
            (BLUE, BLUE_LIGHT, "2", "Questione o barato", "Quando você comprou mais barato antes, como foi a saída das peças? O acabamento agradou as clientes? Teve devolução?"),
            (AMBER, AMBER_LIGHT, "3", "Reposicione o valor", "A diferença de R$ 2 por peça some quando a loja vende 3× mais rápido. Nossas lojistas recuperam o investimento na primeira semana. Peça barata que não vende sai mais caro no final — fica parada no estoque."),
        ], "Nunca baixe o preço como primeiro movimento. Primeiro mostre o custo real de comprar errado."),

        ("\"As vendas estão fracas agora\"", "Momento", TEAL, TEAL_LIGHT, [
            (TEAL, TEAL_LIGHT, "1", "Empatize", "Entendo, está puxado pra muita loja. Você não está sozinha nisso."),
            (BLUE, BLUE_LIGHT, "2", "Reframe estratégico", "Sabe o que as lojistas que estão vendendo bem têm em comum? Estoque renovado. Quando a vitrine está parada com as mesmas peças, o cliente passa em frente."),
            (AMBER, AMBER_LIGHT, "3", "Proposta de entrada", "Que tal começar com um kit menor pra testar sem comprometer muito? Assim você renova a vitrine com investimento controlado e vê o giro acontecer."),
        ], "Não concorde com a fraqueza — reposicione como oportunidade de diferenciação."),

        ("\"Vou pensar\" / \"Deixa eu ver depois\"", "Adiamento", AMBER, AMBER_LIGHT, [
            (TEAL, TEAL_LIGHT, "1", "Não pressione, descubra", "Claro! Mas me conta — tem alguma dúvida que ficou ou alguma coisa que te travou? Às vezes consigo resolver na hora."),
            (BLUE, BLUE_LIGHT, "2", "Crie urgência real", "Só um detalhe: esse lote é limitado. Tenho outras lojistas interessadas nessas peças. Posso reservar por até 24h — assim você pensa com calma sem perder a oportunidade."),
            (AMBER, AMBER_LIGHT, "3", "Diminua o risco", "Se quiser, começa com o mínimo — sem pressão. O importante é você ver a qualidade e o giro. Depois que você comprar uma vez, fica fácil."),
        ], "Objeção de adiamento esconde medo de errar. Diminua o risco percebido e crie urgência real."),

        ("\"Não conheço a marca\" / \"Nunca comprei de vocês\"", "Confiança", PURPLE, PURPLE_LIGHT, [
            (TEAL, TEAL_LIGHT, "1", "Valide a cautela", "Faz todo sentido — você está investindo dinheiro da sua loja, tem que confiar primeiro."),
            (BLUE, BLUE_LIGHT, "2", "Mostre prova social", "Tenho lojistas em [cidade/estado] que compram todo mês — posso te mostrar o feedback delas? [envie print de depoimento real]"),
            (AMBER, AMBER_LIGHT, "3", "Convite de teste", "A melhor forma de conhecer a Graffy é testar. Que tal um pedido menor pra você ver a qualidade na mão e mostrar pra sua cliente?"),
        ], "Depoimentos reais são sua melhor ferramenta. Guarde prints de lojistas satisfeitas."),

        ("\"O mínimo é muito alto pra mim\"", "Quantidade", BLUE, BLUE_LIGHT, [
            (TEAL, TEAL_LIGHT, "1", "Entenda a realidade", "Quanto você costuma investir por compra normalmente?"),
            (BLUE, BLUE_LIGHT, "2", "Ajuste a proposta", "Consigo montar uma grade menor pra você como primeira compra — o importante é você conhecer a qualidade. Depois que as peças girarem, a gente aumenta o pedido juntas."),
            (AMBER, AMBER_LIGHT, "3", "Calcule junto", "[X peças] × R$ [preço] = R$ [total]. Vendendo a R$ [preço varejo], você recupera o investimento vendendo só [N] peças. O resto é lucro puro."),
        ], "Quebre o valor total em unidades e mostre o retorno. Números concretos vencem o medo."),
    ]

    for obj_title, tag, tag_fg, tag_bg, steps, tip_text in objecoes:
        tag_cell = Table([[Paragraph(tag, S("tag", fontName="Helvetica-Bold", fontSize=7.5, textColor=tag_fg))]],
                         colWidths=[None],
                         style=[("BACKGROUND",(0,0),(-1,-1),tag_bg),
                                ("ROUNDEDCORNERS",[4]),
                                ("LEFTPADDING",(0,0),(-1,-1),6),
                                ("RIGHTPADDING",(0,0),(-1,-1),6),
                                ("TOPPADDING",(0,0),(-1,-1),2),
                                ("BOTTOMPADDING",(0,0),(-1,-1),2)])
        inner_cw = CW - 24
        step_items = []
        for s_fg, s_bg, s_num, s_label, s_text in steps:
            step_items.append(step_row(s_num, s_fg, s_bg, s_label.upper(), s_text, inner_cw))
        items = [
            Table([[Paragraph(obj_title, sObjTitle), tag_cell]],
                  colWidths=[inner_cw * 0.72, inner_cw * 0.28],
                  style=[("VALIGN",(0,0),(-1,-1),"MIDDLE"),
                         ("LEFTPADDING",(0,0),(-1,-1),0),
                         ("RIGHTPADDING",(0,0),(-1,-1),0),
                         ("TOPPADDING",(0,0),(-1,-1),0),
                         ("BOTTOMPADDING",(0,0),(-1,-1),0)]),
            Spacer(1, 6),
        ] + step_items + [
            Spacer(1, 5),
            tip_box(tip_text, inner_cw),
        ]
        block = Table([[items]], colWidths=[CW],
                      style=[("BACKGROUND",(0,0),(-1,-1),WHITE),
                             ("ROUNDEDCORNERS",[7]),
                             ("BOX",(0,0),(-1,-1),0.5,GRAY_LINE),
                             ("LEFTPADDING",(0,0),(-1,-1),12),
                             ("RIGHTPADDING",(0,0),(-1,-1),12),
                             ("TOPPADDING",(0,0),(-1,-1),12),
                             ("BOTTOMPADDING",(0,0),(-1,-1),12)])
        story += [KeepTogether(block), Spacer(1, 5*mm)]

    # ══════════════════════════════════════════════════════════════════════
    # PARTE 3 — FLUXO
    # ══════════════════════════════════════════════════════════════════════
    story += [PageBreak(),
              Paragraph("Parte 3 · Fluxo de Condução Comercial", sSection), HLine(), Spacer(1, 4*mm)]

    flow_steps = [
        (1, TEAL, TEAL_LIGHT, "Recepcionar e qualificar",
         "Pergunte sobre o tipo de loja, o que vende, quem é o cliente final. Entender isso vale mais do que falar de produto. Quem qualifica controla a conversa."),
        (2, BLUE, BLUE_LIGHT, "Gerar valor antes do preço",
         "Fale do giro das peças, dos resultados das outras lojistas, da qualidade do acabamento. O preço revelado antes do valor vira objeção automática."),
        (3, AMBER, AMBER_LIGHT, "Apresentar solução personalizada",
         "Envie peças que fazem sentido para o perfil dela — nunca mande o catálogo inteiro. Curadoria gera confiança e facilita a decisão."),
        (4, CORAL, CORAL_LIGHT, "Tratar objeção sem recuar",
         "Objeção é dúvida disfarçada. Valide, questione e reposicione. Nunca concorde com 'tá caro' sem antes mostrar o custo de não comprar."),
        (5, PURPLE, PURPLE_LIGHT, "Fechar e encaminhar",
         "Fechamento por alternativa: ofereça duas opções de kit, nunca 'quer ou não quer'. Peça os dados de forma natural e encaminhe o pedido imediatamente."),
    ]

    for num, fg, bg, title, desc in flow_steps:
        num_cell = Table([[Paragraph(str(num), S("fn", fontName="Helvetica-Bold", fontSize=11, textColor=fg, alignment=TA_CENTER))]],
                         colWidths=[26],
                         style=[("BACKGROUND",(0,0),(-1,-1),bg),
                                ("ROUNDEDCORNERS",[13]),
                                ("LEFTPADDING",(0,0),(-1,-1),0),
                                ("RIGHTPADDING",(0,0),(-1,-1),0),
                                ("TOPPADDING",(0,0),(-1,-1),5),
                                ("BOTTOMPADDING",(0,0),(-1,-1),5),
                                ("ALIGN",(0,0),(-1,-1),"CENTER")])
        content = [Paragraph(title, S("ft", fontName="Helvetica-Bold", fontSize=10, textColor=TEXT_MAIN, spaceAfter=3)),
                   Paragraph(desc, sBodySec)]
        row = Table([[num_cell, content]], colWidths=[36, CW - 36],
                    style=[("VALIGN",(0,0),(-1,-1),"MIDDLE"),
                           ("LEFTPADDING",(0,0),(-1,-1),0),
                           ("RIGHTPADDING",(0,0),(-1,-1),0),
                           ("TOPPADDING",(0,0),(-1,-1),0),
                           ("BOTTOMPADDING",(0,0),(-1,-1),0)])
        block = Table([[row]], colWidths=[CW],
                      style=[("BACKGROUND",(0,0),(-1,-1),WHITE),
                             ("ROUNDEDCORNERS",[7]),
                             ("BOX",(0,0),(-1,-1),0.5,GRAY_LINE),
                             ("LEFTPADDING",(0,0),(-1,-1),12),
                             ("RIGHTPADDING",(0,0),(-1,-1),12),
                             ("TOPPADDING",(0,0),(-1,-1),10),
                             ("BOTTOMPADDING",(0,0),(-1,-1),10)])
        story += [block, Spacer(1, 4*mm)]

    # Follow-up note
    followup = Table([[Paragraph(
        "<b>Follow-up inteligente:</b> Leads que não fecharam — ative em 24h com novidade ou escassez. "
        "Em 72h com depoimento de lojista. Em 7 dias com nova coleção. "
        "<b>Nunca pergunte 'Viu minha mensagem?'</b>",
        S("fu", fontSize=9, leading=14, textColor=TEXT_MAIN))]],
        colWidths=[CW],
        style=[("BACKGROUND",(0,0),(-1,-1),GRAY_BG),
               ("ROUNDEDCORNERS",[6]),
               ("LEFTPADDING",(0,0),(-1,-1),12),
               ("RIGHTPADDING",(0,0),(-1,-1),12),
               ("TOPPADDING",(0,0),(-1,-1),10),
               ("BOTTOMPADDING",(0,0),(-1,-1),10)])
    story += [Spacer(1, 2*mm), followup, Spacer(1, 8*mm)]

    # ── FOOTER ────────────────────────────────────────────────────────────
    footer = Table([[
        Paragraph("Graffy Moda Infantil · Atacado", S("fl", fontSize=8, textColor=WHITE)),
        Paragraph("Desatar Consultoria Comercial · WhatsApp que Vende", S("fr", fontSize=8, textColor=WHITE, alignment=TA_RIGHT))
    ]], colWidths=[CW/2, CW/2],
    style=[("BACKGROUND",(0,0),(-1,-1),TEAL),
           ("ROUNDEDCORNERS",[6]),
           ("LEFTPADDING",(0,0),(-1,-1),14),
           ("RIGHTPADDING",(0,0),(-1,-1),14),
           ("TOPPADDING",(0,0),(-1,-1),10),
           ("BOTTOMPADDING",(0,0),(-1,-1),10),
           ("VALIGN",(0,0),(-1,-1),"MIDDLE")])
    story.append(footer)

    doc.build(story)
    print("PDF gerado com sucesso!")

build_pdf("/mnt/user-data/outputs/Graffy_Painel_Comercial.pdf")
