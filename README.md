# haner896
mi primera página web
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inventario - La Terraza del Hanking</title>
    <style>
        :root {
            --primary-color: #e74c3c;
            --secondary-color: #f39c12;
            --dark-color: #2c3e50;
            --light-color: #ecf0f1;
            --success-color: #27ae60;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
        }
        
        header {
            background: linear-gradient(to right, var(--dark-color), var(--primary-color));
            color: white;
            padding: 1.5rem;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }
        
        .logo {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }
        
        h1, h2, h3 {
            margin-bottom: 1rem;
            color: var(--dark-color);
        }
        
        .section-title {
            border-bottom: 2px solid var(--secondary-color);
            padding-bottom: 0.5rem;
            margin-bottom: 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .menu-category {
            margin-bottom: 3rem;
        }
        
        .menu-items {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .menu-item {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }
        
        .menu-item:hover {
            transform: translateY(-5px);
        }
        
        .item-header {
            background-color: var(--primary-color);
            color: white;
            padding: 1rem;
            text-align: center;
        }
        
        .item-body {
            padding: 1.5rem;
        }
        
        .ingredient-list {
            list-style-type: none;
            margin-bottom: 1rem;
        }
        
        .ingredient-list li {
            display: flex;
            justify-content: space-between;
            padding: 0.3rem 0;
            border-bottom: 1px dashed #eee;
        }
        
        .preparation {
            background-color: #f8f9fa;
            padding: 1rem;
            border-radius: 5px;
            margin-top: 1rem;
            font-style: italic;
        }
        
        .price {
            font-weight: bold;
            color: var(--success-color);
            font-size: 1.2rem;
            text-align: center;
            margin-top: 1rem;
        }
        
        .social-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
            margin: 2rem 0;
        }
        
        .social-link {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: var(--dark-color);
            color: white;
            text-decoration: none;
            transition: all 0.3s ease;
        }
        
        .social-link:hover {
            transform: scale(1.1);
            background-color: var(--primary-color);
        }
        
        .social-icon {
            font-size: 1.5rem;
        }
        
        .rappi-link {
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #00b14f;
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            margin: 2rem auto;
            max-width: 250px;
            transition: all 0.3s ease;
        }
        
        .rappi-link:hover {
            background-color: #009c44;
            transform: scale(1.05);
        }
        
        .rappi-icon {
            margin-right: 0.5rem;
            font-size: 1.5rem;
        }
        
        .inventory-total {
            background-color: var(--dark-color);
            color: white;
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
            margin-top: 2rem;
        }
        
        .total-value {
            font-size: 2rem;
            font-weight: bold;
            color: var(--secondary-color);
            margin-top: 0.5rem;
        }
        
        footer {
            background-color: var(--dark-color);
            color: white;
            text-align: center;
            padding: 1.5rem;
            margin-top: 2rem;
        }
        
        @media (max-width: 768px) {
            .menu-items {
                grid-template-columns: 1fr;
            }
            
            .container {
                padding: 1rem;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <header>
        <div class="logo">
            <i class="fas fa-utensils"></i>
        </div>
        <h1>La Terraza del Hanking</h1>
        <p>Inventario de productos</p>
    </header>

    <div class="container">
        <section class="menu-category">
            <h2 class="section-title">Perros Calientes</h2>
            <div class="menu-items">
                <!-- Perro Clásico -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Perro Clásico</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan para perro</span> <span>80g</span></li>
                            <li><span>Salchicha</span> <span>100g</span></li>
                            <li><span>Salsa de tomate</span> <span>20g</span></li>
                            <li><span>Mostaza</span> <span>15g</span></li>
                            <li><span>Mayonesa</span> <span>20g</span></li>
                            <li><span>Papas en hilo</span> <span>30g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la salchicha, colocar en el pan, añadir las salsas y terminar con las papas en hilo.</p>
                        </div>
                        <div class="price">$12.500</div>
                    </div>
                </div>

                <!-- Perro Especial -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Perro Especial</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan para perro</span> <span>80g</span></li>
                            <li><span>Salchicha</span> <span>100g</span></li>
                            <li><span>Tocineta</span> <span>40g</span></li>
                            <li><span>Queso mozzarella</span> <span>50g</span></li>
                            <li><span>Salsa de tomate</span> <span>20g</span></li>
                            <li><span>Mostaza</span> <span>15g</span></li>
                            <li><span>Mayonesa</span> <span>20g</span></li>
                            <li><span>Papas en hilo</span> <span>30g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la salchicha, añadir tocineta y queso, gratinar, luego añadir las salsas y papas en hilo.</p>
                        </div>
                        <div class="price">$18.000</div>
                    </div>
                </div>

                <!-- Perro Hawaiano -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Perro Hawaiano</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan para perro</span> <span>80g</span></li>
                            <li><span>Salchicha</span> <span>100g</span></li>
                            <li><span>Piña en trozos</span> <span>50g</span></li>
                            <li><span>Salsa agridulce</span> <span>25g</span></li>
                            <li><span>Queso mozzarella</span> <span>40g</span></li>
                            <li><span>Mayonesa</span> <span>20g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la salchicha, añadir piña y salsa agridulce, gratinar con queso y terminar con mayonesa.</p>
                        </div>
                        <div class="price">$16.500</div>
                    </div>
                </div>

                <!-- Perro Mexicano -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Perro Mexicano</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan para perro</span> <span>80g</span></li>
                            <li><span>Salchicha</span> <span>100g</span></li>
                            <li><span>Guacamole</span> <span>60g</span></li>
                            <li><span>Pico de gallo</span> <span>50g</span></li>
                            <li><span>Jalapeños</span> <span>20g</span></li>
                            <li><span>Crema agria</span> <span>25g</span></li>
                            <li><span>Salsa picante</span> <span>15g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la salchicha, añadir guacamole, pico de gallo, jalapeños y terminar con crema agria y salsa picante.</p>
                        </div>
                        <div class="price">$17.800</div>
                    </div>
                </div>

                <!-- Perro BBQ -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Perro BBQ</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan para perro</span> <span>80g</span></li>
                            <li><span>Salchicha</span> <span>100g</span></li>
                            <li><span>Salsa BBQ</span> <span>40g</span></li>
                            <li><span>Cebolla caramelizada</span> <span>50g</span></li>
                            <li><span>Tocineta</span> <span>30g</span></li>
                            <li><span>Queso cheddar</span> <span>40g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la salchicha, añadir salsa BBQ, cebolla caramelizada, tocineta y gratinar con queso cheddar.</p>
                        </div>
                        <div class="price">$19.200</div>
                    </div>
                </div>
            </div>
        </section>

        <section class="menu-category">
            <h2 class="section-title">Hamburguesas</h2>
            <div class="menu-items">
                <!-- Hamburguesa Clásica -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Hamburguesa Clásica</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan de hamburguesa</span> <span>100g</span></li>
                            <li><span>Carne de res</span> <span>150g</span></li>
                            <li><span>Lechuga</span> <span>30g</span></li>
                            <li><span>Tomate</span> <span>40g</span></li>
                            <li><span>Cebolla</span> <span>25g</span></li>
                            <li><span>Salsa de la casa</span> <span>25g</span></li>
                            <li><span>Queso americano</span> <span>40g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la carne a la parrilla, añadir queso, armar la hamburguesa con los vegetales y la salsa.</p>
                        </div>
                        <div class="price">$15.000</div>
                    </div>
                </div>

                <!-- Hamburguesa Doble Carne -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Hamburguesa Doble Carne</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan de hamburguesa</span> <span>120g</span></li>
                            <li><span>Carne de res (2)</span> <span>300g</span></li>
                            <li><span>Lechuga</span> <span>40g</span></li>
                            <li><span>Tomate</span> <span>50g</span></li>
                            <li><span>Cebolla</span> <span>30g</span></li>
                            <li><span>Salsa de la casa</span> <span>30g</span></li>
                            <li><span>Queso americano (2)</span> <span>80g</span></li>
                            <li><span>Tocineta</span> <span>40g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar las dos carnes, añadir queso y tocineta, armar la hamburguesa con los vegetales y la salsa.</p>
                        </div>
                        <div class="price">$24.500</div>
                    </div>
                </div>

                <!-- Hamburguesa Vegetariana -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Hamburguesa Vegetariana</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan de hamburguesa integral</span> <span>100g</span></li>
                            <li><span>Medallón de garbanzos</span> <span>150g</span></li>
                            <li><span>Lechuga</span> <span>40g</span></li>
                            <li><span>Tomate</span> <span>50g</span></li>
                            <li><span>Cebolla morada</span> <span>30g</span></li>
                            <li><span>Pepinillos</span> <span>25g</span></li>
                            <li><span>Salsa yogurt</span> <span>30g</span></li>
                            <li><span>Aguacate</span> <span>60g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Dorar el medallón de garbanzos, armar la hamburguesa con los vegetales frescos y la salsa de yogurt.</p>
                        </div>
                        <div class="price">$18.500</div>
                    </div>
                </div>

                <!-- Hamburguesa Gourmet -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Hamburguesa Gourmet</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan brioche</span> <span>120g</span></li>
                            <li><span>Carne angus</span> <span>180g</span></li>
                            <li><span>Lechuga romana</span> <span>30g</span></li>
                            <li><span>Tomate heirloom</span> <span>50g</span></li>
                            <li><span>Cebolla caramelizada</span> <span>50g</span></li>
                            <li><span>Queso brie</span> <span>60g</span></li>
                            <li><span>Tocineta</span> <span>40g</span></li>
                            <li><span>Salsa trufada</span> <span>25g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la carne angus a punto, añadir queso brie, tocineta crujiente y armar con los ingredientes gourmet.</p>
                        </div>
                        <div class="price">$29.900</div>
                    </div>
                </div>

                <!-- Hamburguesa Picante -->
                <div class="menu-item">
                    <div class="item-header">
                        <h3>Hamburguesa Picante</h3>
                    </div>
                    <div class="item-body">
                        <h4>Ingredientes:</h4>
                        <ul class="ingredient-list">
                            <li><span>Pan de hamburguesa</span> <span>100g</span></li>
                            <li><span>Carne de res picante</span> <span>160g</span></li>
                            <li><span>Lechuga</span> <span>30g</span></li>
                            <li><span>Tomate</span> <span>40g</span></li>
                            <li><span>Jalapeños</span> <span>30g</span></li>
                            <li><span>Cebolla morada</span> <span>25g</span></li>
                            <li><span>Queso pepper jack</span> <span>50g</span></li>
                            <li><span>Salsa picante</span> <span>20g</span></li>
                        </ul>
                        <div class="preparation">
                            <h4>Preparación:</h4>
                            <p>Cocinar la carne sazonada con especias picantes, añadir queso pepper jack, jalapeños y salsa picante.</p>
                        </div>
                        <div class="price">$21.800</div>
                    </div>
                </div>
            </div>
        </section>

        <div class="social-links">
            <a href="https://twitter.com" class="social-link" target="_blank">
                <i class="fab fa-twitter social-icon"></i>
            </a>
            <a href="https://facebook.com" class="social-link" target="_blank">
                <i class="fab fa-facebook-f social-icon"></i>
            </a>
            <a href="https://instagram.com" class="social-link" target="_blank">
                <i class="fab fa-instagram social-icon"></i>
            </a>
            <a href="https://wa.me/573001234567" class="social-link" target="_blank">
                <i class="fab fa-whatsapp social-icon"></i>
            </a>
            <a href="https://t.me/laterrazadelhanking" class="social-link" target="_blank">
                <i class="fab fa-telegram social-icon"></i>
            </a>
            <a href="https://youtube.com" class="social-link" target="_blank">
                <i class="fab fa-youtube social-icon"></i>
            </a>
            <a href="mailto:laterrazadelhanking@gmail.com" class="social-link" target="_blank">
                <i class="far fa-envelope social-icon"></i>
            </a>
        </div>

        <a href="https://www.rappi.com.co/restaurantes" class="rappi-link" target="_blank">
            <i class="fas fa-motorcycle rappi-icon"></i>
            Pedir por Rappi
        </a>

        <div class="inventory-total">
            <h3>Valor Total del Inventario</h3>
            <div class="total-value">$2.450.000</div>
            <p>Pesos Colombianos</p>
        </div>
    </div>

    <footer>
        <p>&copy; 2023 La Terraza del Hanking - Todos los derechos reservados</p>
    </footer>
</body>
</html>
