<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sinais de Negociação IA</title>
    <!-- Estilos CSS -->
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background-color: #0f172a;
            color: #ffffff;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .container {
            background: linear-gradient(145deg, #1e293b, #0f172a);
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
            width: 90%;
            max-width: 600px;
            padding: 20px;
            text-align: center;
            overflow: hidden;
        }
        h1 {
            font-size: 2rem;
            margin-bottom: 20px;
            color: #6366f1;
        }
        .info-box {
            background: #1e293b;
            border-radius: 10px;
            padding: 15px;
            margin: 10px 0;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s ease;
        }
        .info-box:hover {
            transform: scale(1.02);
        }
        .signal-box {
            background: #1e293b;
            border-radius: 10px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s ease;
        }
        .signal-box:hover {
            transform: scale(1.05);
        }
        .signal {
            font-size: 1.5rem;
            font-weight: bold;
            margin: 10px 0;
        }
        .call {
            color: #16a34a;
        }
        .put {
            color: #dc2626;
        }
        .chart-container {
            position: relative;
            margin-top: 20px;
        }
        canvas {
            max-width: 100%;
            height: auto;
        }
        .ball {
            position: absolute;
            width: 15px;
            height: 15px;
            background-color: #ffcc00;
            border-radius: 50%;
            transform: translate(-50%, -50%);
            animation: bounce 1s infinite alternate;
        }
        @keyframes bounce {
            0% {
                transform: translate(-50%, -50%) scale(1);
            }
            100% {
                transform: translate(-50%, -50%) scale(1.2);
            }
        }
        footer {
            margin-top: 20px;
            font-size: 0.9rem;
            color: #94a3b8;
        }
    </style>
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
    <div class="container">
        <h1>Sinais de Negociação IA</h1>

        <!-- Informações do Ativo -->
        <div class="info-box">
            <p><strong>Ativo:</strong> <span id="asset">EUR/USD</span></p>
            <p><strong>Acertividade:</strong> <span id="accuracy">--%</span></p>
        </div>

        <!-- Sinal de Negociação -->
        <div class="signal-box">
            <p>Próximo Sinal:</p>
            <div id="signal" class="signal">Aguardando...</div>
            <p><strong>Hora de Execução:</strong> <span id="execution-time">--:--</span></p>
        </div>

        <!-- Gráfico de Preços -->
        <div class="chart-container">
            <canvas id="priceChart"></canvas>
            <div id="ball" class="ball"></div>
        </div>

        <footer>
            Desenvolvido com ❤️ usando IA e tecnologia moderna.
        </footer>
    </div>

    <!-- Script JavaScript -->
    <script>
        // Variáveis globais
        const currencyPairs = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD", "BTCUSDT", "ETHUSDT"];
        let currentPairIndex = 0;
        let accuracy = 0; // Acurácia inicial (será calculada)
        const signals = ['CALL ↑', 'PUT ↓']; // Adicionando setas aos sinais
        let currentIndex = 0;

        // Função para calcular o próximo minuto
        function getNextMinute() {
            const now = new Date();
            const nextMinute = new Date(now.getTime());
            nextMinute.setMinutes(now.getMinutes() + 1);
            nextMinute.setSeconds(0);
            return `${String(nextMinute.getHours()).padStart(2, '0')}:${String(nextMinute.getMinutes()).padStart(2, '0')}`;
        }

        // Função para atualizar o ativo automaticamente
        function updateAsset() {
            currentPairIndex = (currentPairIndex + 1) % currencyPairs.length;
            const selectedPair = currencyPairs[currentPairIndex];
            document.getElementById('asset').textContent = formatPair(selectedPair);
        }

        // Função para formatar o par de moedas
        function formatPair(pair) {
            return pair.replace(/(\w{3})(\w{3})/, "$1/$2");
        }

        // Função para gerar dados históricos fictícios
        function generateHistoricalData() {
            const data = [];
            for (let i = 0; i < 24; i++) {
                data.push(Math.random() * 100 + 50); // Valores fictícios entre 50 e 150
            }
            return data;
        }

        // Função para calcular a tendência com base nos dados históricos
        function calculateTrend(data) {
            const avg = data.reduce((sum, value) => sum + value, 0) / data.length;
            const lastValue = data[data.length - 1];
            return lastValue > avg ? 'CALL ↑' : 'PUT ↓';
        }

        // Função para calcular a acurácia
        function calculateAccuracy(data, trend) {
            const avg = data.reduce((sum, value) => sum + value, 0) / data.length;
            const correctSignals = data.filter(value => (value > avg && trend === 'CALL ↑') || (value <= avg && trend === 'PUT ↓')).length;
            return Math.round((correctSignals / data.length) * 100);
        }

        // Função para atualizar o sinal
        function updateSignal() {
            const signalElement = document.getElementById('signal');
            const executionTimeElement = document.getElementById('execution-time');

            // Gerar dados históricos fictícios
            const historicalData = generateHistoricalData();

            // Calcular a tendência
            const trend = calculateTrend(historicalData);

            // Calcular a acurácia
            accuracy = calculateAccuracy(historicalData, trend);

            // Atualizar elementos na tela
            signalElement.textContent = trend;
            signalElement.className = `signal ${trend.includes('CALL') ? 'call' : 'put'}`;
            document.getElementById('accuracy').textContent = `${accuracy}%`;
            executionTimeElement.textContent = getNextMinute();
        }

        // Gráfico de preços simulado
        const ctx = document.getElementById('priceChart').getContext('2d');
        const priceChart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: Array.from({ length: 10 }, (_, i) => `Min ${i + 1}`),
                datasets: [{
                    label: 'Preço',
                    data: Array.from({ length: 10 }, () => Math.random() * 100 + 50),
                    borderColor: '#6366f1',
                    backgroundColor: 'rgba(99, 102, 241, 0.2)',
                    borderWidth: 2,
                    tension: 0.4
                }]
            },
            options: {
                responsive: true,
                plugins: {
                    legend: {
                        display: false
                    }
                },
                scales: {
                    x: {
                        grid: {
                            display: false
                        }
                    },
                    y: {
                        beginAtZero: false,
                        grid: {
                            color: 'rgba(255, 255, 255, 0.1)'
                        }
                    }
                }
            }
        });

        // Atualizar gráfico dinamicamente
        setInterval(() => {
            priceChart.data.datasets[0].data.push(Math.random() * 100 + 50);
            priceChart.data.datasets[0].data.shift();
            priceChart.update();

            // Atualizar posição da bolinha
            updateBallPosition();
        }, 60000);

        // Função para atualizar a posição da bolinha
        function updateBallPosition() {
            const ball = document.getElementById('ball');
            const lastDataPoint = priceChart.data.datasets[0].data[priceChart.data.datasets[0].data.length - 1];
            const chartArea = priceChart.chartArea;

            // Calcular posição relativa
            const x = chartArea.left + chartArea.width * 0.9; // Último ponto no eixo X
            const y = chartArea.bottom - ((lastDataPoint - priceChart.scales.y.min) / (priceChart.scales.y.max - priceChart.scales.y.min)) * chartArea.height;

            // Atualizar posição da bolinha
            ball.style.left = `${x}px`;
            ball.style.top = `${y}px`;

            // Inverter sinal com base no preço
            const signalElement = document.getElementById('signal');
            if (lastDataPoint > 75) {
                signalElement.textContent = 'CALL ↑';
                signalElement.className = 'signal call';
            } else if (lastDataPoint < 75) {
                signalElement.textContent = 'PUT ↓';
                signalElement.className = 'signal put';
            }
        }

        // Atualizar tudo a cada minuto
        setInterval(() => {
            updateAsset();
            updateSignal();
        }, 60000);

        // Inicializar informações
        document.getElementById('asset').textContent = formatPair(currencyPairs[currentPairIndex]);
        document.getElementById('accuracy').textContent = `--%`;
        document.getElementById('execution-time').textContent = getNextMinute();
    </script>
</body>
</html>