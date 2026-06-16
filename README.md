# Zippy-Agent-
import React, { useState, useEffect } from 'react';

const CryptoScanner = () => {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);

  const scanMarket = async () => {
    try {
      // Fetching market data from CoinGecko
      const response = await fetch(
        'https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=volume_desc&per_page=100&sparkline=false'
      );
      const json = await response.json();
      setData(json);
      setLoading(false);
    } catch (err) {
      console.error("Scanner Error:", err);
    }
  };

  useEffect(() => {
    scanMarket();
    // Auto-scan every 45 seconds to keep data fresh without hitting rate limits
    const interval = setInterval(scanMarket, 45000);
    return () => clearInterval(interval);
  }, []);

  return (
    <div style={{ background: '#09090b', color: '#f4f4f5', minHeight: '100vh', padding: '20px' }}>
      <h1>ZIPPY Market Scanner</h1>
      {loading ? <p>Scanning global liquidity...</p> : (
        <table style={{ width: '100%', borderCollapse: 'collapse' }}>
          <thead>
            <tr>
              <th>Asset</th>
              <th>Price</th>
              <th>24h Vol</th>
            </tr>
          </thead>
          <tbody>
            {data.map(coin => (
              <tr key={coin.id} style={{ borderBottom: '1px solid #27272a' }}>
                <td>{coin.symbol.toUpperCase()}</td>
                <td>${coin.current_price.toLocaleString()}</td>
                <td>${coin.total_volume.toLocaleString()}</td>
              </tr>
            ))}
          </tbody>
        </table>
      )}
    </div>
  );
};

export default CryptoScanner;
