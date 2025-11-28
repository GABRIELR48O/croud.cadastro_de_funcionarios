4 OPERAÇÕES
 
Operação | Significado | Função no Código
CREATE |	Criar novo registro	| adicionar_func()
READ	| Ler/Mostrar registros |	listar_funcionarios()
UPDATE |	Alterar dados |	atualizar_func()
DELETE |	Remover registros |	excluir_func()

Funcionalidades do Sistema
- Interface moderna com tema escuro
- avegação intuitiva
- Banco de dados automático e local
Cadastro de Funcionários (CRUD)
- Adicionar funcionários com:
  
- Nome

- Cargo

- Salário

- Setor

- Telefone

- E-mail

- Data de admissão

Listar todos os funcionários

Selecionar funcionário para edição

Atualizar dados

Excluir funcionários

Folha de Pagamento

Para cada funcionário, o sistema permite:

Registrar folha com:

- Mês e ano
- Horas extras
- Benefícios
- Descontos
- Cálculo automático do total líquido
  
Visualizar histórico de folhas cadastradas

Salvar folha vinculada ao funcionário

Excluir folhas quando funcionário é removido

O sistema calcula:

- Total Líquido = Salário Base + Horas Extras + Benefícios - Descontos

  import sqlite3
import tkinter as tk
from tkinter import ttk, messagebox
 
 
def conectar():
    con = sqlite3.connect("funcionarios.db")
    cur = con.cursor()
 
    cur.execute("""
        CREATE TABLE IF NOT EXISTS funcionarios (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nome TEXT NOT NULL,
            cargo TEXT,
            salario REAL,
            setor TEXT,
            telefone TEXT,
            email TEXT,
            admissao TEXT
        )
    """)
 
    cur.execute("""
        CREATE TABLE IF NOT EXISTS folha_pagamento (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            funcionario_id INTEGER,
            mes INTEGER,
            ano INTEGER,
            horas_extras REAL,
            beneficios REAL,
            descontos REAL,
            total_liquido REAL,
            FOREIGN KEY(funcionario_id) REFERENCES funcionarios(id)
        )
    """)
 
    con.commit()
    return con
 
con = conectar()
 
 
 
def adicionar_func():
    dados = (
        nome_var.get(),
        cargo_var.get(),
        salario_var.get(),
        setor_var.get(),
        telefone_var.get(),
        email_var.get(),
        admissao_var.get()
    )
 
    if dados[0].strip() == "":
        messagebox.showwarning("Atenção", "Nome é obrigatório.")
        return
 
    cur = con.cursor()
    cur.execute("""
        INSERT INTO funcionarios
        (nome, cargo, salario, setor, telefone, email, admissao)
        VALUES (?, ?, ?, ?, ?, ?, ?)
    """, dados)
    con.commit()
    listar_funcionarios()
    limpar_campos()
 
 
def listar_funcionarios():
    for i in tabela.get_children():
        tabela.delete(i)
 
    cur = con.cursor()
    cur.execute("SELECT * FROM funcionarios")
    for linha in cur.fetchall():
        tabela.insert("", "end", values=linha)
 
 
def selecionar_func(event):
    item = tabela.selection()
    if not item:
        return
    valores = tabela.item(item)["values"]
 
    id_var.set(valores[0])
    nome_var.set(valores[1])
    cargo_var.set(valores[2])
    salario_var.set(valores[3])
    setor_var.set(valores[4])
    telefone_var.set(valores[5])
    email_var.set(valores[6])
    admissao_var.set(valores[7])
 
    carregar_folhas(valores[0])
 
 
def atualizar_func():
    if id_var.get() == "":
        messagebox.showwarning("Atenção", "Selecione um funcionário.")
        return
 
    dados = (
        nome_var.get(), cargo_var.get(), salario_var.get(), setor_var.get(),
        telefone_var.get(), email_var.get(), admissao_var.get(), id_var.get()
    )
 
    cur = con.cursor()
    cur.execute("""
        UPDATE funcionarios SET
        nome=?, cargo=?, salario=?, setor=?, telefone=?, email=?, admissao=?
        WHERE id=?
    """, dados)
    con.commit()
    listar_funcionarios()
 
 
def excluir_func():
    if id_var.get() == "":
        messagebox.showwarning("Atenção", "Selecione um funcionário.")
        return
 
    if messagebox.askyesno("Confirmar", "Excluir funcionário e folhas?"):
        cur = con.cursor()
        cur.execute("DELETE FROM folha_pagamento WHERE funcionario_id=?", (id_var.get(),))
        cur.execute("DELETE FROM funcionarios WHERE id=?", (id_var.get(),))
        con.commit()
        listar_funcionarios()
        limpar_campos()
 
 
def limpar_campos():
    id_var.set("")
    nome_var.set("")
    cargo_var.set("")
    salario_var.set("")
    setor_var.set("")
    telefone_var.set("")
    email_var.set("")
    admissao_var.set("")
 
    for i in tabela_folha.get_children():
        tabela_folha.delete(i)
 
 
 
def calcular_total():
    try:
        sal = float(salario_var.get())
        extra = float(horas_extra_var.get())
        bene = float(benef_var.get())
        desc = float(desc_var.get())
 
        total = sal + extra + bene - desc
        total_var.set(f"{total:.2f}")
    except:
        total_var.set("0.00")
 
 
def adicionar_folha():
    if id_var.get() == "":
        messagebox.showwarning("Atenção", "Selecione um funcionário.")
        return
 
    dados = (
        id_var.get(),
        mes_var.get(),
        ano_var.get(),
        horas_extra_var.get(),
        benef_var.get(),
        desc_var.get(),
        total_var.get()
    )
 
    cur = con.cursor()
    cur.execute("""
        INSERT INTO folha_pagamento
        (funcionario_id, mes, ano, horas_extras, beneficios, descontos, total_liquido)
        VALUES (?, ?, ?, ?, ?, ?, ?)
    """, dados)
    con.commit()
    carregar_folhas(id_var.get())
 
 
def carregar_folhas(func_id):
    for i in tabela_folha.get_children():
        tabela_folha.delete(i)
 
    cur = con.cursor()
    cur.execute("""
        SELECT mes, ano, horas_extras, beneficios, descontos, total_liquido
        FROM folha_pagamento
        WHERE funcionario_id=?
    """, (func_id,))
 
    for linha in cur.fetchall():
        tabela_folha.insert("", "end", values=linha)
 
 
 
janela = tk.Tk()
janela.title("Cadastro + Folha de Pagamento")
janela.geometry("1000x650")
 
# Variáveis funcionários
id_var = tk.StringVar()
nome_var = tk.StringVar()
cargo_var = tk.StringVar()
salario_var = tk.StringVar()
setor_var = tk.StringVar()
telefone_var = tk.StringVar()
email_var = tk.StringVar()
admissao_var = tk.StringVar()
 
 
mes_var = tk.StringVar()
ano_var = tk.StringVar()
horas_extra_var = tk.StringVar(value="0")
benef_var = tk.StringVar(value="0")
desc_var = tk.StringVar(value="0")
total_var = tk.StringVar(value="0")
 
 
frame1 = tk.LabelFrame(janela, text="Cadastro de Funcionários")
frame1.pack(fill="x", padx=10, pady=10)
 
campos = [
    ("Nome", nome_var), ("Cargo", cargo_var), ("Salário", salario_var),
    ("Setor", setor_var), ("Telefone", telefone_var),
    ("E-mail", email_var), ("Admissão", admissao_var)
]
 
for i, (lbl, var) in enumerate(campos):
    tk.Label(frame1, text=lbl).grid(row=i, column=0, sticky="w")
    tk.Entry(frame1, textvariable=var, width=30).grid(row=i, column=1)
 
tk.Button(frame1, text="Adicionar", command=adicionar_func).grid(row=0, column=2, padx=10)
tk.Button(frame1, text="Atualizar", command=atualizar_func).grid(row=1, column=2, padx=10)
tk.Button(frame1, text="Excluir", command=excluir_func).grid(row=2, column=2, padx=10)
tk.Button(frame1, text="Limpar", command=limpar_campos).grid(row=3, column=2, padx=10)
 
# Tabela funcionários
tabela = ttk.Treeview(janela, columns=("ID","Nome","Cargo","Salário","Setor","Telefone","Email","Admissão"), show="headings")
for col in tabela["columns"]:
    tabela.heading(col, text=col)
    tabela.column(col, width=120)
tabela.pack(fill="x", padx=10)
tabela.bind("<<TreeviewSelect>>", selecionar_func)
 
# Folha de pagamento
frame2 = tk.LabelFrame(janela, text="Folha de Pagamento")
frame2.pack(fill="x", padx=10, pady=10)
 
tk.Label(frame2, text="Mês:").grid(row=0, column=0)
tk.Entry(frame2, textvariable=mes_var, width=10).grid(row=0, column=1)
 
tk.Label(frame2, text="Ano:").grid(row=0, column=2)
tk.Entry(frame2, textvariable=ano_var, width=10).grid(row=0, column=3)
 
tk.Label(frame2, text="Horas Extras:").grid(row=1, column=0)
tk.Entry(frame2, textvariable=horas_extra_var, width=10).grid(row=1, column=1)
 
tk.Label(frame2, text="Benefícios:").grid(row=1, column=2)
tk.Entry(frame2, textvariable=benef_var, width=10).grid(row=1, column=3)
 
tk.Label(frame2, text="Descontos:").grid(row=1, column=4)
tk.Entry(frame2, textvariable=desc_var, width=10).grid(row=1, column=5)
 
tk.Label(frame2, text="Total Líquido:").grid(row=1, column=6)
tk.Entry(frame2, textvariable=total_var, width=12, state="readonly").grid(row=1, column=7)
 
tk.Button(frame2, text="Calcular", command=calcular_total).grid(row=2, column=6, pady=5)
tk.Button(frame2, text="Salvar Folha", command=adicionar_folha).grid(row=2, column=7, pady=5)
 
# Tabela folha
tabela_folha = ttk.Treeview(janela, columns=("Mês","Ano","Extras","Benefícios","Descontos","Total"), show="headings", height=7)
for col in tabela_folha["columns"]:
    tabela_folha.heading(col, text=col)
    tabela_folha.column(col, width=120)
tabela_folha.pack(fill="x", padx=10, pady=10)
 
listar_funcionarios()
janela.mainloop()
