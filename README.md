  <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; display: flex; align-items: center; justify-content: center; }
        .container { background: white; border-radius: 20px; box-shadow: 0 20px 40px rgba(0,0,0,0.1); padding: 40px; max-width: 500px; width: 90%; text-align: center; }
        h1 { color: #333; margin-bottom: 20px; font-size: 2.5em; }
        p { color: #666; margin-bottom: 30px; line-height: 1.6; }
        #paypal-button-container { margin: 30px 0; }
        .amount { background: #f8f9fa; padding: 20px; border-radius: 10px; margin: 20px 0; font-size: 1.5em; color: #28a745; font-weight: bold; }
        .features { display: flex; flex-wrap: wrap; justify-content: center; gap: 15px; margin: 30px 0; }
        .feature { background: #e9ecef; padding: 10px 20px; border-radius: 25px; font-size: 0.9em; color: #495057; }
        footer { margin-top: 30px; color: #999; font-size: 0.9em; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🏦 Central de Pago</h1>
        
        <div class="amount"> 24.99 €</div>
        
        <div id="pagar"></div>
        
        <div class="features">
            <div class="feature">🔒 SSL Seguro</div>
            <div class="feature">Tarjetas + PayPal</div>
        </div>
        
        <footer>Integrado con PayPal. © 2026 Tu Central de Pago.</footer>
    </div>

    <script>
        paypal.Buttons({
            createOrder: function(data, actions) {
                return actions.order.create({
                    purchase_units: [{
                        amount: {
                            value: '19.99'  // Cambia el monto aquí
                        }
                    }]
                });
            },
            onApprove: function(data, actions) {
                return actions.order.capture().then(function(details) {
                    alert('¡Pago completado! Gracias, ' + details.payer.name.given_name);
                    // Aquí puedes redirigir o enviar datos a tu servidor
                });
            },
            onError: function(err) {
                console.error('Error en pago:', err);
                alert('Error en el pago. Inténtalo de nuevo.');
            }
        }).render('#paypal-button-container');
    </script>
</body>
</html>
