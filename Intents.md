```javascript
{"intents":[
  { "tag": "saudacao",
    "patterns":["Ola","Opa","Oi", "tudo bem","como vai"],
    "responses": ["Oi","Olá"]
  },
  { "tag": "despedida",
    "patterns":["valeu","tchau","Obrigado","fui","beleza"],
    "responses": ["Até breve","Falou"]
  },
  { "tag": "submissao",
    "patterns":["Como faço a submissão do meu projeto no PIPE?","Onde envio meu projeto?"],
    "responses": ["A submissão de propostas ao PIPE pode ser feita a qualquer momento do ano pelo SAGe! Clique no link a seguir: https://sage.fapesp.br/SAGe_WEB/jsp/loginAdm.jsp"]
  },
  {
    "tag": "oQueEhPIPE",
    "patterns": ["O que é o PIPE?", "O que significa PIPE?", "Para que serve o PIPE?"],
    "responses": ["O PIPE-FAPESP (Pesquisa Inovativa em Pequenas Empresas) apoia a execução de pesquisa científica e/ou tecnológica em micro, pequenas e médias empresas no Estado de São Paulo."]
  },
  {
    "tag": "empresaPIPE",
    "patterns": ["Preciso ter uma empresa para solicitar o PIPE?", "Necessito já ter uma empresa para solicitar o PIPE?"],
    "responses": ["Não. A FAPESP analisa propostas de empresas ainda não constituídas. Empresas startup ainda não constituídas legalmente são incentivadas a submeter. Nos casos em que a proposta for recomendada, o proponente deverá então abrir formalmente a empresa antes da concessão da proposta."]
  },
  {
    "tag": "quandoEnviar",
    "patterns": ["Quando posso submeter uma proposta ao PIPE?", "Quando começa o envio ao PIPE?"],
    "responses": ["As propostas para o PIPE Fase 1, Fase 2 e PIPE Invest são recebidas em fluxo contínuo durante todo o ano."]
  }
]
}
```