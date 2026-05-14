>>> rota raiz antes de ser alterada <<<

app.get('/'), (req, res) =>; {
return res.json({
mensagem: 'API Estação meteorológica',
descricao: ';Rota /api/leituras lê dados do PostgreSQL.',
});
};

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




resultado das rotas:

http://localhost:3000/

{
  "mensagem": "API Estação Meteorológica",
  "descricao": "API para consulta de leituras meteorológicas armazenadas no PostgreSQL.",
  "rotasDisponiveis": {
    "listarTodasAsLeituras": "GET /api/leituras",
    "pesquisarLeiturasPorData": "GET /api/leituras/data/2026-04-01"
  },
  "formatoDaData": "YYYY-MM-DD",
  "exemploDeUso": "http://localhost:3000/api/leituras/data/2026-04-01"
}


http://localhost:3000/api/leituras

[
  {
    "id": 1,
    "station_id": "EM-ARACATUBA-01",
    "timestamp": "2026-04-01T11:00:00.000Z",
    "temperature_c": 24.5,
    "humidity_pct": 72.1
  },
  {
    "id": 2,
    "station_id": "EM-ARACATUBA-01",
    "timestamp": "2026-04-01T12:00:00.000Z",
    "temperature_c": 25.8,
    "humidity_pct": 69.4
  },
  {
    "id": 3,
    "station_id": "EM-ARACATUBA-01",
    "timestamp": "2026-04-01T13:00:00.000Z",
    "temperature_c": 27.2,
    "humidity_pct": 65.8
  },
  {
    "id": 4,
    "station_id": "EM-ARACATUBA-01",
    "timestamp": "2026-04-02T11:00:00.000Z",
    "temperature_c": 23.9,
    "humidity_pct": 74.3
  },
  {
    "id": 5,
    "station_id": "EM-ARACATUBA-01",
    "timestamp": "2026-04-02T12:00:00.000Z",
    "temperature_c": 25.1,
    "humidity_pct": 70.6
  },
  {
    "id": 6,
    "station_id": "EM-ARACATUBA-01",
    "timestamp": "2026-04-02T13:00:00.000Z",
    "temperature_c": 26.7,
    "humidity_pct": 67.2
  }
]

http://localhost:3000/api/leituras/data/2026-04-01


{
  "dataPesquisada": "2026-04-01",
  "total": 3,
  "leituras": [
    {
      "id": 1,
      "station_id": "EM-ARACATUBA-01",
      "timestamp": "2026-04-01T11:00:00.000Z",
      "temperature_c": 24.5,
      "humidity_pct": 72.1
    },
    {
      "id": 2,
      "station_id": "EM-ARACATUBA-01",
      "timestamp": "2026-04-01T12:00:00.000Z",
      "temperature_c": 25.8,
      "humidity_pct": 69.4
    },
    {
      "id": 3,
      "station_id": "EM-ARACATUBA-01",
      "timestamp": "2026-04-01T13:00:00.000Z",
      "temperature_c": 27.2,
      "humidity_pct": 65.8
    }
  ]
}


resultado do teste da rota invalida:

http://localhost:3000/api/leituras/data/01-04-2026

{
  "mensagem": "Formato de data inválido. Use o formato YYYY-MM-DD.",
  "exemplo": "2026-05-11"
}