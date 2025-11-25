<!DOCTYPE html>
<html>
<head>
    <title>Formulario de Pedido - Catering</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; background-color: #f4f4f9; }
        .container { max-width: 600px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        h1, h2 { color: #333; }
        input[type="text"], input[type="number"], input[type="email"], input[type="date"], input[type="time"], select, textarea {
            width: 100%; padding: 10px; margin: 8px 0; display: inline-block; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box;
        }
        button {
            background-color: #4CAF50; color: white; padding: 10px 15px; margin: 8px 0; border: none; border-radius: 4px; cursor: pointer;
            width: auto;
        }
        button:hover { background-color: #45a049; }
        .producto-item { border: 1px solid #ddd; padding: 15px; margin-bottom: 15px; border-radius: 4px; background-color: #fafafa; }
        .delete-btn { background-color: #f44336; float: right; padding: 5px 10px; font-size: 12px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Orden de Pedido - Catering</h1>
        
        <form id="orderForm" action="https://n8n.7sajras.site/webhook/37ad6c48-b03d-489f-b2b4-492b254725c1" method="POST"> 
            
            <h2>Datos del Cliente</h2>
            <input type="text" name="Nombres" placeholder="Nombres" required><br>
            <input type="text" name="Telefono" placeholder="Teléfono" required><br>
            <input type="email" name="Correo_electronico" placeholder="Correo electrónico" required><br>
            
            <hr>
            
            <h2>Productos y Cantidad</h2>
            <div id="productos-container">
                <div class="producto-item">
                    <label>Producto o Servicio:</label>
                    <select name="producto[]" required>
                        <option value="">-- Seleccione Producto --</option>
                        <option value="DESAYUNO Ejecutivo - S/.28.00">DESAYUNO Ejecutivo (S/.28.00)</option>
                        <option value="DESAYUNO Criollo personal - S/.38.00">DESAYUNO Criollo personal (S/.38.00)</option>
                        <option value="DESAYUNO Criollo Buffet - S/.45.00">DESAYUNO Criollo Buffet (S/.45.00)</option>
                        <option value="COFFEE BREAK Tradicional 1 - S/.29.00">COFFEE BREAK Tradicional 1 (S/.29.00)</option>
                        <option value="COFFEE BREAK Tradicional 2 - S/.26.00">COFFEE BREAK Tradicional 2 (S/.26.00)</option>
                        <option value="COFFEE BREAK Tradicional 3 - S/.24.00">COFFEE BREAK Tradicional 3 (S/.24.00)</option>
                        <option value="COFFEE BREAK PM - S/.18.50">COFFEE BREAK PM (S/.18.50)</option>
                        <option value="COFFEE BREAK Especial 1 - S/.34.00">COFFEE BREAK Especial 1 (S/.34.00)</option>
                        <option value="COFFEE BREAK Especial 2 - S/.31.50">COFFEE BREAK Especial 2 (S/.31.50)</option>
                        <option value="COFFEE BREAK Especial 3 - S/.29.50">COFFEE BREAK Especial 3 (S/.29.50)</option>
                        <option value="BOX LUNCH Tradicional 1 - S/.14.80">BOX LUNCH Tradicional 1 (S/.14.80)</option>
                        <option value="BOX LUNCH Tradicional 2 - S/.18.00">BOX LUNCH Tradicional 2 (S/.18.00)</option>
                        <option value="BOX LUNCH Tradicional 3 - S/.20.00">BOX LUNCH Tradicional 3 (S/.20.00)</option>
                        <option value="BOX LUNCH Especial 1 - S/.23.50">BOX LUNCH Especial 1 (S/.23.50)</option>
                        <option value="BOX LUNCH Especial 2 - S/.27.00">BOX LUNCH Especial 2 (S/.27.00)</option>
                        <option value="BOX LUNCH Especial 3 - S/.31.00">BOX LUNCH Especial 3 (S/.31.00)</option>
                        <option value="ADICIONAL Ensalada de frutas - S/.7.50">ADICIONAL Ensalada de frutas (S/.7.50)</option>
                        <option value="COMBO SALUDABLE 1 - S/.16.90">COMBO SALUDABLE 1 (S/.16.90)</option>
                        <option value="COMBO SALUDABLE 2 - S/.25.90">COMBO SALUDABLE 2 (S/.25.90)</option>
                        <option value="COMBO SALUDABLE 3 - S/.23.90">COMBO SALUDABLE 3 (S/.23.90)</option>
                        </select>
                    
                    <label>Cantidad (Abierta):</label>
                    <input type="number" name="cantidad[]" placeholder="Cantidad" min="1" required>
                </div>
            </div>

            <button type="button" onclick="agregarProducto()">+ Agregar Otro Producto</button>
            
            <hr>

            <h2>Detalles de Entrega</h2>
            <label>Fecha de entrega:</label>
            <input type="date" name="Fecha_entrega" required><br>
            <label>Hora de entrega:</label>
            <input type="time" name="Hora_entrega" required><br>
            <textarea name="Direccion_entrega" placeholder="Dirección entrega" required></textarea><br>
            <textarea name="Observaciones" placeholder="Observaciones"></textarea><br>

            <button type="submit" style="background-color: #007bff;">Enviar Pedido</button>
        </form>
    </div>

    <script>
    function agregarProducto() {
        const container = document.getElementById('productos-container');
        const lastProductBlock = container.lastElementChild;
        const newProduct = lastProductBlock.cloneNode(true);
        
        newProduct.querySelector('select').selectedIndex = 0;
        newProduct.querySelector('input[type="number"]').value = '';
        
        const deleteBtn = document.createElement('button');
        deleteBtn.textContent = 'Eliminar';
        deleteBtn.className = 'delete-btn';
        deleteBtn.type = 'button';
        deleteBtn.onclick = function() {
            if (document.querySelectorAll('#productos-container .producto-item').length > 1) {
                container.removeChild(newProduct);
            } else {
                alert("Debe haber al menos un producto en el pedido.");
            }
        };
        
        // Remove existing delete button before appending, if cloning the first item
        const existingDeleteBtn = newProduct.querySelector('.delete-btn');
        if (existingDeleteBtn) {
            existingDeleteBtn.remove();
        }
        
        newProduct.appendChild(deleteBtn);
        container.appendChild(newProduct);
    }
    
    // Ensure the first item has a delete button (logic adapted for the single-item initial state)
    document.addEventListener('DOMContentLoaded', function() {
        const firstItem = document.querySelector('#productos-container .producto-item');
        
        if (firstItem) {
            const deleteBtn = document.createElement('button');
            deleteBtn.textContent = 'Eliminar';
            deleteBtn.className = 'delete-btn';
            deleteBtn.type = 'button';
            deleteBtn.onclick = function() {
                if (document.querySelectorAll('#productos-container .producto-item').length > 1) {
                    firstItem.remove();
                } else {
                    alert("Debe haber al menos un producto en el pedido.");
                }
            };
            // Add the button only if it's not already there (prevents duplication)
            if (!firstItem.querySelector('.delete-btn')) {
                firstItem.appendChild(deleteBtn);
            }
        }
    });

    </script>
</body>
</html>
