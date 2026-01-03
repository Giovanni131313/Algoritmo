 // Exemplo ilustrativo (Node.js) — verificar robots.txt e depois buscar página pública
// Requer: npm i axios robots-parser
const axios = require('axios');
const RobotsParser = require('robots-parser');

async function canFetch(url, userAgent = 'MyIndexerBot/1.0') {
  try {
    const { origin } = new URL(url);
    const robotsUrl = `${origin}/robots.txt`;
    const res = await axios.get(robotsUrl, { timeout: 5000 });
    const robots = RobotsParser(robotsUrl, res.data);
    return robots.isAllowed(url, userAgent);
  } catch (e) {
    // Se não existir robots.txt ou erro, tratar com cuidado — aqui assumimos permitido
    return true;
  }
}

async function fetchIfAllowed(url) {
  const userAgent = 'MeuAgente/1.0 (+seu-site.example)';
  if (!await canFetch(url, userAgent)) {
    console.log('Bloqueado por robots.txt:', url);
    return null;
  }
  // Respeitar rate limiting externo — espere entre pedidos em produção
  try {
    const res = await axios.get(url, { headers: { 'User-Agent': userAgent }, timeout: 10000 });
    // Aqui pode verificar meta robots no HTML para noindex e extrair título/descrição
    return res.data;
  } catch (e) {
    console.log('Erro ao buscar:', url, e.message);
    return null;
  }
}
