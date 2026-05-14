>>> rota raiz antes de ser alterada <<<

app.get('/', (req, res) => {
  res.status(200).json({
    mensagem: 'API Estação meteorológica',
    rotas: {
      todasLeituras: '/api/leituras',
      pesquisaPorData: '/api/leituras/data/2026-04-01'
    }
  });
});


>>> rota alterada <<<

app.get('/', (req, res) => {
  return res.json({
    mensagem: 'API Estação Meteorológica',
    descricao: 'API para consulta de leituras meteorológicas armazenadas no PostgreSQL.',
    rotasDisponiveis: {
      listarTodasAsLeituras: 'GET /api/leituras',
      pesquisarLeiturasPorData: 'GET /api/leituras/data/2026-04-01',
    },
    formatoDaData: 'YYYY-MM-DD',
    exemploDeUso: 'http://localhost:3000/api/leituras/data/2026-04-01',
  });
});
