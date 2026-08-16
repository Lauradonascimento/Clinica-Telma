<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clínica Telma · Gestão Profissional</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
         :root {
            --primary: #0f766e;
            --primary-light: #14b8a6;
            --primary-dark: #0d5a52;
            --accent: #ec4899;
            --accent-light: #f472b6;
            --danger: #dc2626;
            --success: #16a34a;
            --warning: #ea580c;
            --bg: #fafaf9;
            --surface: #ffffff;
            --surface-2: #f5f5f4;
            --border: #e7e5e4;
            --text: #1c1917;
            --text-2: #57534e;
            --text-3: #8b8680;
            --trans: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --font-display: 'Playfair Display', serif;
            --font-body: 'Inter', sans-serif;
        }
        
        html {
            scroll-behavior: smooth;
        }
        
        body {
            font-family: var(--font-body);
            background: var(--bg);
            color: var(--text);
            line-height: 1.6;
            overflow-x: hidden;
        }
        /* LOGO & BRANDING */
        
        .logo {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            font-size: 1.3rem;
            font-weight: 700;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            cursor: pointer;
        }
        
        .logo[onclick] {
            cursor: pointer;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 800;
            font-size: 1.1rem;
        }
        /* NAVBAR */
        
        .navbar {
            background: var(--surface);
            border-bottom: 1px solid var(--border);
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
        }
        
        .navbar-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .navbar-menu {
            display: flex;
            gap: 2rem;
            align-items: center;
        }
        
        .navbar-menu a {
            color: var(--text-2);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: color var(--trans);
            position: relative;
        }
        
        .navbar-menu a:hover {
            color: var(--primary);
        }
        
        .navbar-menu a.active::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            border-radius: 2px;
        }
        
        .navbar-auth {
            display: flex;
            gap: 1rem;
            align-items: center;
        }
        
        .btn {
            padding: 0.6rem 1.4rem;
            border-radius: 8px;
            border: none;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all var(--trans);
            font-family: var(--font-body);
            display: inline-flex;
            align-items: center;
            gap: 6px;
            text-decoration: none;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
        }
        
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 16px rgba(15, 118, 110, 0.3);
        }
        
        .btn-secondary {
            background: var(--surface-2);
            color: var(--text);
            border: 1px solid var(--border);
        }
        
        .btn-secondary:hover {
            background: var(--border);
        }
        
        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }
        
        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }
        
        .btn-danger {
            background: var(--danger);
            color: white;
        }
        
        .btn-danger:hover {
            background: #b91c1c;
        }
        
        .btn-sm {
            padding: 0.4rem 0.8rem;
            font-size: 0.8rem;
        }
        /* HERO SECTION */
        
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 8rem 2rem;
            text-align: center;
        }
        
        .hero h1 {
            font-family: var(--font-display);
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 1rem;
            line-height: 1.2;
        }
        
        .hero p {
            font-size: 1.3rem;
            opacity: 0.95;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .hero-cta {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }
        /* FEATURES */
        
        .features {
            padding: 6rem 2rem;
            background: var(--bg);
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .section-title {
            font-family: var(--font-display);
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 3rem;
            color: var(--primary);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }
        
        .feature-card {
            background: var(--surface);
            padding: 2rem;
            border-radius: 12px;
            border: 1px solid var(--border);
            transition: all var(--trans);
            text-align: center;
        }
        
        .feature-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 24px rgba(0, 0, 0, 0.1);
            border-color: var(--primary-light);
        }
        
        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
            margin: 0 auto 1.5rem;
        }
        
        .feature-card h3 {
            font-size: 1.2rem;
            margin-bottom: 0.8rem;
            color: var(--text);
        }
        
        .feature-card p {
            color: var(--text-2);
            font-size: 0.95rem;
        }
        /* PAGES */
        
        .page {
            display: none;
            animation: fadeIn 0.4s ease-in;
        }
        
        .page.active {
            display: block;
        }
        
        .page .container {
            padding-top: 2rem;
        }
        
        .page-container {
            padding-top: 2rem;
        }
        
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        /* LOGIN PAGE */
        
        .auth-container {
            max-width: 420px;
            margin: 4rem auto;
            padding: 2rem;
            background: var(--surface);
            border-radius: 12px;
            border: 1px solid var(--border);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }
        
        .auth-container h2 {
            font-family: var(--font-display);
            font-size: 2rem;
            margin-bottom: 0.5rem;
            color: var(--primary);
        }
        
        .auth-container p {
            color: var(--text-2);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }
        
        .form-group {
            margin-bottom: 1.2rem;
        }
        
        .form-group label {
            display: block;
            font-weight: 600;
            margin-bottom: 0.4rem;
            color: var(--text);
            font-size: 0.9rem;
        }
        
        .form-group input {
            width: 100%;
            padding: 0.7rem 1rem;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-family: var(--font-body);
            font-size: 0.95rem;
            transition: border-color var(--trans);
            background: var(--bg);
        }
        
        .form-group input:focus {
            outline: none;
            border-color: var(--primary);
            background: white;
        }
        
        .auth-links {
            display: flex;
            gap: 0.5rem;
            font-size: 0.9rem;
            color: var(--text-2);
            margin-top: 1.5rem;
        }
        
        .auth-links a {
            color: var(--primary);
            cursor: pointer;
            text-decoration: none;
            font-weight: 600;
        }
        /* DASHBOARD */
        
        .dashboard-header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
            padding: 2rem;
            margin-bottom: 2rem;
        }
        
        .dashboard-title {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }
        
        .dashboard-title h2 {
            font-family: var(--font-display);
            font-size: 2rem;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
        }
        
        .stat-card {
            background: rgba(255, 255, 255, 0.15);
            padding: 1.2rem;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            -webkit-backdrop-filter: blur(10px);
            backdrop-filter: blur(10px);
        }
        
        .stat-number {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 0.3rem;
        }
        
        .stat-label {
            font-size: 0.85rem;
            opacity: 0.9;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        /* TABS */
        
        .tab-group {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 2rem;
            background: var(--surface);
            padding: 0.5rem;
            border-radius: 10px;
            border: 1px solid var(--border);
            width: fit-content;
        }
        
        .tab-btn {
            padding: 0.6rem 1.2rem;
            background: transparent;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.9rem;
            color: var(--text-2);
            transition: all var(--trans);
            font-family: var(--font-body);
        }
        
        .tab-btn.active {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
        }
        /* CARDS & LISTS */
        
        .card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 1.5rem;
            margin-bottom: 1.5rem;
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid var(--border);
            flex-wrap: wrap;
            gap: 1rem;
        }
        
        .card-header h3 {
            font-size: 1.3rem;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .list-empty {
            text-align: center;
            padding: 3rem 1rem;
            color: var(--text-3);
        }
        
        .list-empty-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
            opacity: 0.5;
        }
        /* MODALS */
        
        .modal-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.5);
            -webkit-backdrop-filter: blur(4px);
            backdrop-filter: blur(4px);
            z-index: 200;
            align-items: center;
            justify-content: center;
            padding: 1rem;
        }
        
        .modal-overlay.open {
            display: flex;
        }
        
        .modal {
            background: var(--surface);
            border-radius: 12px;
            max-width: 500px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            padding: 2rem;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            position: relative;
        }
        
        .modal-close {
            position: absolute;
            top: 1.5rem;
            right: 1.5rem;
            background: var(--surface-2);
            border: none;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            color: var(--text);
            transition: all var(--trans);
        }
        
        .modal-close:hover {
            background: var(--border);
        }
        
        .modal h3 {
            font-family: var(--font-display);
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            color: var(--primary);
        }
        
        .modal-actions {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
            padding-top: 1.5rem;
            border-top: 1px solid var(--border);
        }
        
        .modal-actions button {
            flex: 1;
        }
        /* TOAST */
        
        .toast-container {
            position: fixed;
            top: 2rem;
            right: 2rem;
            z-index: 300;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }
        
        .toast {
            background: var(--surface);
            padding: 1rem 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            display: flex;
            align-items: center;
            gap: 1rem;
            min-width: 300px;
            animation: slideIn 0.3s ease-out;
        }
        
        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }
        
        .toast.success {
            border-left: 4px solid var(--success);
        }
        
        .toast.error {
            border-left: 4px solid var(--danger);
        }
        
        .toast.info {
            border-left: 4px solid var(--primary);
        }
        
        .toast-icon {
            font-size: 1.2rem;
        }
        
        .toast.success .toast-icon {
            color: var(--success);
        }
        
        .toast.error .toast-icon {
            color: var(--danger);
        }
        
        .toast.info .toast-icon {
            color: var(--primary);
        }
        /* TABLE */
        
        .table-wrapper {
            overflow-x: auto;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.9rem;
        }
        
        thead {
            background: var(--surface-2);
            border-bottom: 2px solid var(--border);
        }
        
        th {
            padding: 1rem;
            text-align: left;
            font-weight: 600;
            color: var(--text);
            text-transform: uppercase;
            font-size: 0.8rem;
            letter-spacing: 0.5px;
        }
        
        td {
            padding: 1rem;
            border-bottom: 1px solid var(--border);
        }
        
        tbody tr:hover {
            background: var(--surface-2);
        }
        
        .badge {
            display: inline-block;
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.3px;
        }
        
        .badge-success {
            background: #d1fae5;
            color: var(--success);
        }
        
        .badge-pending {
            background: #fef3c7;
            color: var(--warning);
        }
        
        .badge-danger {
            background: #fee2e2;
            color: var(--danger);
        }
        
        .container-page {
            padding-top: 2rem;
        }
        /* RESPONSIVE */
        
        @media (max-width: 768px) {
            .navbar {
                padding: 1rem;
            }
            .navbar-menu {
                gap: 1rem;
                font-size: 0.85rem;
            }
            .hero {
                padding: 4rem 1rem;
            }
            .hero h1 {
                font-size: 2.5rem;
            }
            .hero p {
                font-size: 1rem;
            }
            .features {
                padding: 3rem 1rem;
            }
            .section-title {
                font-size: 2rem;
            }
            .dashboard-title h2 {
                font-size: 1.5rem;
            }
            .modal {
                padding: 1.5rem;
            }
            .toast-container {
                right: 1rem;
                left: 1rem;
            }
            .toast {
                min-width: auto;
            }
        }
        
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid var(--border);
            border-top-color: var(--primary);
            border-radius: 50%;
            animation: spin 0.8s linear infinite;
        }
        
        @keyframes spin {
            to {
                transform: rotate(360deg);
            }
        }
        
        .navbar-menu.hidden {
            display: none;
        }
        
        .form-group textarea {
            padding: 0.7rem 1rem;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-family: var(--font-body);
            font-size: 0.95rem;
            width: 100%;
            min-height: 150px;
            resize: vertical;
        }
    </style>
</head>

<body>

    <!-- NAVBAR -->
    <nav class="navbar" id="navbar">
        <div class="navbar-container">
            <div class="logo" onclick="navigateTo('home')">
                <div class="logo-icon">CT</div>
                <span>Clínica Telma</span>
            </div>
            <div class="navbar-menu hidden" id="navMenu">
                <a href="#" onclick="navigateTo('dashboard'); return false;" class="active">Dashboard</a>
                <a href="#" onclick="navigateTo('clients'); return false;">Clientes</a>
                <a href="#" onclick="navigateTo('appointments'); return false;">Atendimentos</a>
                <a href="#" onclick="navigateTo('financial'); return false;">Financeiro</a>
                <a href="#" onclick="navigateTo('notes'); return false;">Agenda</a>
            </div>
            <div class="navbar-auth" id="navAuth">
                <button class="btn btn-secondary" onclick="navigateTo('login')">Entrar</button>
                <button class="btn btn-primary" onclick="navigateTo('register')">Cadastro</button>
            </div>
        </div>
    </nav>

    <!-- TOAST CONTAINER -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- HOME PAGE -->
    <div class="page active" id="home">
        <section class="hero">
            <h1>Gestão para Sua Clínica</h1>
            <p>Organize clientes, atendimentos, financeiro e agenda em um único lugar. Seguro, prático e colaborativo.</p>
            <div class="hero-cta">
                <button type="button" class="btn btn-secondary btn-hero-cta" onclick="navigateTo('login')">Acessar Sistema</button>
                <button type="button" class="btn btn-outline" onclick="scrollToFeatures()">Saiba Mais</button>
            </div>
        </section>

        <section class="features" id="featuresSection">
            <div class="container">
                <h2 class="section-title">Recursos Principais</h2>
                <div class="features-grid">
                    <div class="feature-card">
                        <div class="feature-icon"><i class="fas fa-users"></i></div>
                        <h3>Gestão de Clientes</h3>
                        <p>Mantenha todos os dados dos seus clientes organizados: contato, histórico médico e procedimentos.</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"><i class="fas fa-calendar-check"></i></div>
                        <h3>Agenda de Atendimentos</h3>
                        <p>Registre e acompanhe todos os atendimentos com datas, horários e observações profissionais.</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"><i class="fas fa-chart-bar"></i></div>
                        <h3>Controle Financeiro</h3>
                        <p>Monitore entradas e saídas, mantenha controle de saldo e gere relatórios financeiros.</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"><i class="fas fa-sticky-note"></i></div>
                        <h3>Agenda de Anotações</h3>
                        <p>Crie lembretes, anote observações importantes e mantenha tudo documentado.</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"><i class="fas fa-lock"></i></div>
                        <h3>Segurança de Dados</h3>
                        <p>Seus dados são armazenados com segurança local. Acesso protegido por autenticação.</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"><i class="fas fa-users-cog"></i></div>
                        <h3>Multi-Usuário</h3>
                        <p>Vários membros da equipe podem acessar o sistema simultaneamente com suas contas.</p>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- LOGIN PAGE -->
    <div class="page" id="login">
        <div class="container">
            <div class="auth-container">
                <h2>Bem-vindo!</h2>
                <p>Acesse sua conta para continuar</p>
                <div class="form-group">
                    <label for="loginEmail">E-mail</label>
                    <input type="email" id="loginEmail" placeholder="seu@email.com">
                </div>
                <div class="form-group">
                    <label for="loginPassword">Senha</label>
                    <input type="password" id="loginPassword" placeholder="••••••••">
                </div>
                <button type="button" class="btn btn-primary login-btn" onclick="handleLogin()">Entrar</button>
                <div class="auth-links">
                    Não tem conta? <a onclick="navigateTo('register')">Cadastre-se aqui</a>
                </div>
            </div>
        </div>
    </div>

    <!-- REGISTER PAGE -->
    <div class="page" id="register">
        <div class="container">
            <div class="auth-container">
                <h2>Criar Conta</h2>
                <p>Cadastre-se para acessar o sistema</p>
                <div class="form-group">
                    <label for="regName">Nome Completo</label>
                    <input type="text" id="regName" placeholder="Seu nome">
                </div>
                <div class="form-group">
                    <label for="regEmail">E-mail</label>
                    <input type="email" id="regEmail" placeholder="seu@email.com">
                </div>
                <div class="form-group">
                    <label for="regPassword">Senha</label>
                    <input type="password" id="regPassword" placeholder="••••••••" minlength="6">
                </div>
                <button type="submit" class="btn btn-primary" onclick="handleRegister()">Cadastrar</button>
                <div class="auth-links">
                    Já tem conta? <a onclick="navigateTo('login')">Faça login aqui</a>
                </div>
            </div>
        </div>
    </div>

    <!-- DASHBOARD PAGE -->
    <div class="page" id="dashboard">
        <div class="dashboard-header">
            <div class="dashboard-title">
                <i class="fas fa-chart-line dashboard-icon"></i>
                <div>
                    <h2>Dashboard</h2>
                    <p class="dashboard-subtitle">Olá, <span id="dashboardUserName">usuário</span></p>
                </div>
            </div>
            <div class="stats-grid" id="statsGrid">
                <div class="stat-card">
                    <div class="stat-number" id="stat-clients">0</div>
                    <div class="stat-label">Clientes</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="stat-appointments">0</div>
                    <div class="stat-label">Atendimentos</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="stat-balance">R$ 0</div>
                    <div class="stat-label">Saldo</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="stat-notes">0</div>
                    <div class="stat-label">Anotações</div>
                </div>
            </div>
        </div>

        <div class="container container-page-top">
            <div class="card">
                <div class="card-header">
                    <h3><i class="fas fa-star"></i> Últimos Clientes</h3>
                    <button type="button" class="btn btn-primary" onclick="navigateTo('clients')">Ver Todos</button>
                </div>
                <div id="dashboardClients" class="list-empty">
                    <div class="list-empty-icon"><i class="fas fa-users"></i></div>
                    <p>Nenhum cliente cadastrado ainda</p>
                </div>
            </div>

            <div class="card">
                <div class="card-header">
                    <h3><i class="fas fa-clock"></i> Próximos Atendimentos</h3>
                    <button type="button" class="btn btn-primary" onclick="navigateTo('appointments')">Ver Agenda</button>
                </div>
                <div id="dashboardAppointments" class="list-empty">
                    <div class="list-empty-icon"><i class="fas fa-calendar"></i></div>
                    <p>Nenhum atendimento agendado</p>
                </div>
            </div>
        </div>
    </div>

    <!-- CLIENTS PAGE -->
    <div class="page" id="clients">
        <div class="container container-page-top">
            <div class="card">
                <div class="card-header">
                    <h3><i class="fas fa-users"></i> Meus Clientes</h3>
                    <button type="button" class="btn btn-primary" onclick="openClientModal()"><i class="fas fa-plus"></i> Novo Cliente</button>
                </div>
                <div id="clientsList"></div>
            </div>
        </div>
    </div>

    <!-- APPOINTMENTS PAGE -->
    <div class="page" id="appointments">
        <div class="container container-page-top">
            <div class="card">
                <div class="card-header">
                    <h3><i class="fas fa-calendar-check"></i> Atendimentos</h3>
                    <button type="button" class="btn btn-primary" onclick="openAppointmentModal()"><i class="fas fa-plus"></i> Novo Atendimento</button>
                </div>
                <div id="appointmentsList"></div>
            </div>
        </div>
    </div>

    <!-- FINANCIAL PAGE -->
    <div class="page" id="financial">
        <div class="container container-page-top">
            <div class="card">
                <div class="card-header">
                    <h3><i class="fas fa-money-bill-wave"></i> Controle Financeiro</h3>
                    <button type="button" class="btn btn-primary" onclick="openTransactionModal()"><i class="fas fa-plus"></i> Novo Lançamento</button>
                </div>
                <div id="transactionsList"></div>
            </div>
        </div>
    </div>

    <!-- NOTES PAGE -->
    <div class="page" id="notes">
        <div class="container container-page-top">
            <div class="card">
                <div class="card-header">
                    <h3><i class="fas fa-sticky-note"></i> Agenda de Anotações</h3>
                    <button class="btn btn-primary" onclick="openNoteModal()"><i class="fas fa-plus"></i> Nova Anotação</button>
                </div>
                <div id="notesList"></div>
            </div>
        </div>
    </div>

    <!-- CLIENT MODAL -->
    <div class="modal-overlay" id="clientModal">
        <div class="modal">
            <button class="modal-close" onclick="closeModal('clientModal')">×</button>
            <h3 id="clientModalTitle">Novo Cliente</h3>
            <div class="form-group">
                <label for="clientName">Nome Completo *</label>
                <input type="text" id="clientName" placeholder="Nome do cliente">
            </div>
            <div class="form-group">
                <label for="clientPhone">Telefone</label>
                <input type="tel" id="clientPhone" placeholder="(00) 00000-0000">
            </div>
            <div class="form-group">
                <label for="clientEmail">E-mail</label>
                <input type="email" id="clientEmail" placeholder="email@exemplo.com">
            </div>
            <div class="form-group">
                <label for="clientBirthdate">Nascimento</label>
                <input type="date" id="clientBirthdate">
            </div>
            <div class="form-group">
                <label for="clientDocument">CPF/RG</label>
                <input type="text" id="clientDocument" placeholder="000.000.000-00">
            </div>
            <div class="form-group">
                <label for="clientSurgery">Cirurgia/Procedimento</label>
                <input type="text" id="clientSurgery" placeholder="ex: Blefaroplastia">
            </div>
            <div class="form-group">
                <label for="clientDoctor">Médico(a)</label>
                <input type="text" id="clientDoctor" placeholder="Dr(a). Nome">
            </div>
            <div class="form-group">
                <label for="clientSessions">Nº de Sessões</label>
                <input type="number" id="clientSessions" placeholder="0" min="0">
            </div>
            <div class="form-group">
                <label for="clientValue">Valor (R$)</label>
                <input type="number" id="clientValue" placeholder="0,00" min="0" step="0.01">
            </div>
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="closeModal('clientModal')">Cancelar</button>
                <button class="btn btn-primary" onclick="saveClient()">Salvar</button>
            </div>
        </div>
    </div>

    <!-- APPOINTMENT MODAL -->
    <div class="modal-overlay" id="appointmentModal">
        <div class="modal">
            <button class="modal-close" onclick="closeModal('appointmentModal')">×</button>
            <h3 id="appointmentModalTitle">Novo Atendimento</h3>
            <div class="form-group">
                <label for="appointmentClient">Cliente *</label>
                <select id="appointmentClient"></select>
            </div>
            <div class="form-group">
                <label for="appointmentDate">Data *</label>
                <input type="date" id="appointmentDate">
            </div>
            <div class="form-group">
                <label for="appointmentStartTime">Início</label>
                <input type="time" id="appointmentStartTime">
            </div>
            <div class="form-group">
                <label for="appointmentEndTime">Término</label>
                <input type="time" id="appointmentEndTime">
            </div>
            <div class="form-group">
                <label for="appointmentProtocol">Protocolo/Procedimento</label>
                <input type="text" id="appointmentProtocol" placeholder="ex: Drenagem linfática">
            </div>
            <div class="form-group">
                <label for="appointmentNotes">Observações</label>
                <textarea id="appointmentNotes" class="modal-textarea" placeholder="Anotações do atendimento..."></textarea>
            </div>
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="closeModal('appointmentModal')">Cancelar</button>
                <button class="btn btn-primary" onclick="saveAppointment()">Salvar</button>
            </div>
        </div>
    </div>

    <!-- TRANSACTION MODAL -->
    <div class="modal-overlay" id="transactionModal">
        <div class="modal">
            <button class="modal-close" onclick="closeModal('transactionModal')">×</button>
            <h3 id="transactionModalTitle">Novo Lançamento</h3>
            <div class="form-group">
                <label for="transactionType">Tipo *</label>
                <select id="transactionType">
                <option value="entrada">⬆️ Entrada</option>
                <option value="saida">⬇️ Saída</option>
            </select>
            </div>
            <div class="form-group">
                <label for="transactionDate">Data *</label>
                <input type="date" id="transactionDate">
            </div>
            <div class="form-group">
                <label for="transactionDescription">Descrição *</label>
                <input type="text" id="transactionDescription" placeholder="ex: Pagamento consulta">
            </div>
            <div class="form-group">
                <label for="transactionAmount">Valor (R$) *</label>
                <input type="number" id="transactionAmount" placeholder="0,00" min="0.01" step="0.01">
            </div>
            <div class="form-group">
                <label for="transactionClient">Cliente (opcional)</label>
                <select id="transactionClient">
                <option value="">Nenhum</option>
            </select>
            </div>
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="closeModal('transactionModal')">Cancelar</button>
                <button class="btn btn-primary" onclick="saveTransaction()">Salvar</button>
            </div>
        </div>
    </div>

    <!-- NOTE MODAL -->
    <div class="modal-overlay" id="noteModal">
        <div class="modal">
            <button class="modal-close" onclick="closeModal('noteModal')">×</button>
            <h3 id="noteModalTitle">Nova Anotação</h3>
            <div class="form-group">
                <label for="noteTitle">Título *</label>
                <input type="text" id="noteTitle" placeholder="Título da anotação">
            </div>
            <div class="form-group">
                <label for="noteDate">Data/Hora *</label>
                <input type="datetime-local" id="noteDate">
            </div>
            <div class="form-group">
                <label for="noteContent">Conteúdo *</label>
                <textarea id="noteContent" placeholder="Escreva sua anotação;"></textarea>
            </div>
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="closeModal('noteModal')">Cancelar</button>
                <button class="btn btn-primary" onclick="saveNote()">Salvar</button>
            </div>
        </div>
    </div>

    <script>
        // ════════════════════════════════════════════════════════
        // CLÍNICA TELMA 
        // ════════════════════════════════════════════════════════

        'use strict';

        // DATA STORAGE
        const DB_KEY = 'clinica_telma_db';
        const AUTH_KEY = 'clinica_telma_user';

        let currentUser = null;
        let appData = {
            users: [],
            clients: [],
            appointments: [],
            transactions: [],
            notes: []
        };

        // INIT
        function initApp() {
            loadData();
            checkAuth();
            renderPage();
        }

        function loadData() {
            try {
                const stored = localStorage.getItem(DB_KEY);
                if (stored) {
                    const parsed = JSON.parse(stored);
                    appData = {
                        users: parsed.users || [],
                        clients: parsed.clients || [],
                        appointments: parsed.appointments || [],
                        transactions: parsed.transactions || [],
                        notes: parsed.notes || []
                    };
                }
            } catch (e) {
                console.error('Erro ao carregar dados:', e);
            }
        }

        function saveData() {
            try {
                localStorage.setItem(DB_KEY, JSON.stringify(appData));
            } catch (e) {
                console.error('Erro ao salvar:', e);
                showToast('Erro ao salvar dados', 'error');
            }
        }

        // AUTH
        function checkAuth() {
            const stored = localStorage.getItem(AUTH_KEY);
            if (stored) {
                try {
                    currentUser = JSON.parse(stored);
                } catch (e) {
                    logout();
                }
            }
        }

        function handleLogin() {
            const email = document.getElementById('loginEmail').value.trim();
            const password = document.getElementById('loginPassword').value;

            if (!email || !password) {
                showToast('Preencha e-mail e senha', 'error');
                return;
            }

            const user = appData.users.find(u => u.email === email && u.password === password);
            if (!user) {
                showToast('E-mail ou senha incorretos', 'error');
                return;
            }

            currentUser = user;
            localStorage.setItem(AUTH_KEY, JSON.stringify(user));
            showToast('Bem-vindo!', 'success');
            navigateTo('dashboard');
        }

        function handleRegister() {
            const name = document.getElementById('regName').value.trim();
            const email = document.getElementById('regEmail').value.trim();
            const password = document.getElementById('regPassword').value;

            if (!name || !email || !password || password.length < 6) {
                showToast('Preencha todos os campos corretamente', 'error');
                return;
            }

            if (appData.users.find(u => u.email === email)) {
                showToast('Este e-mail já está cadastrado', 'error');
                return;
            }

            const user = {
                id: Date.now(),
                name,
                email,
                password,
                createdAt: new Date().toISOString()
            };

            appData.users.push(user);
            saveData();
            currentUser = user;
            localStorage.setItem(AUTH_KEY, JSON.stringify(user));
            showToast('Conta criada com sucesso!', 'success');
            navigateTo('dashboard');
        }

        function logout() {
            currentUser = null;
            localStorage.removeItem(AUTH_KEY);
            navigateTo('home');
            showToast('Desconectado com sucesso', 'info');
        }

        // NAVIGATION
        function navigateTo(page) {
            if (page !== 'home' && page !== 'login' && page !== 'register' && !currentUser) {
                navigateTo('login');
                return;
            }

            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(page).classList.add('active');

            if (page === 'dashboard') renderDashboard();
            if (page === 'clients') renderClients();
            if (page === 'appointments') renderAppointments();
            if (page === 'financial') renderTransactions();
            if (page === 'notes') renderNotes();

            // Update navbar
            const navAuth = document.getElementById('navAuth');
            const navMenu = document.getElementById('navMenu');
            if (currentUser) {
                navAuth.innerHTML = `
                <span style="color: var(--text-2);">Olá, ${currentUser.name.split(' ')[0]}</span>
                <button class="btn btn-secondary" onclick="logout()">Sair</button>
            `;
                navMenu.style.display = 'flex';
            } else {
                navAuth.innerHTML = `
                <button class="btn btn-secondary" onclick="navigateTo('login')">Entrar</button>
                <button class="btn btn-primary" onclick="navigateTo('register')">Cadastro</button>
            `;
                navMenu.style.display = 'none';
            }
        }

        function renderPage() {
            navigateTo(currentUser ? 'dashboard' : 'home');
        }

        // DASHBOARD
        function renderDashboard() {
            document.getElementById('dashboardUserName').textContent = currentUser.name;

            const clients = appData.clients.filter(c => c.userId === currentUser.id);
            const appointments = appData.appointments.filter(a => a.userId === currentUser.id);
            const transactions = appData.transactions.filter(t => t.userId === currentUser.id);
            const notes = appData.notes.filter(n => n.userId === currentUser.id);

            document.getElementById('stat-clients').textContent = clients.length;
            document.getElementById('stat-appointments').textContent = appointments.length;

            const balance = transactions.reduce((sum, t) => {
                return t.type === 'entrada' ? sum + Number(t.amount) : sum - Number(t.amount);
            }, 0);
            document.getElementById('stat-balance').textContent = formatMoney(balance);
            document.getElementById('stat-notes').textContent = notes.length;

            // Recent clients
            const recentClients = clients.slice(-3).reverse();
            const clientsHtml = recentClients.length ? recentClients.map(c => `
            <div style="padding: 1rem; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center;">
                <div>
                    <strong>${escapeHtml(c.name)}</strong><br>
                    <small style="color: var(--text-3);">${c.phone || 'Sem telefone'}</small>
                </div>
                <span class="badge badge-success">${c.sessions || 0} sessões</span>
            </div>
        `).join('') : '<div class="list-empty"><p>Nenhum cliente</p></div>';
            document.getElementById('dashboardClients').innerHTML = clientsHtml;

            // Recent appointments
            const recentAppointments = appointments.slice(-3).reverse();
            const appointmentsHtml = recentAppointments.length ? recentAppointments.map(a => {
                const client = clients.find(c => c.id === a.clientId);
                return `
                <div style="padding: 1rem; border-bottom: 1px solid var(--border);">
                    <strong>${client ? escapeHtml(client.name) : 'Cliente'}</strong><br>
                    <small style="color: var(--text-3);">${formatDate(a.date)} às ${a.startTime || '--'}</small>
                </div>
            `;
            }).join('') : '<div class="list-empty"><p>Nenhum atendimento</p></div>';
            document.getElementById('dashboardAppointments').innerHTML = appointmentsHtml;
        }

        // CLIENTS
        let editingClientId = null;

        function renderClients() {
            const clients = appData.clients.filter(c => c.userId === currentUser.id);
            const html = clients.length ? clients.map(c => `
            <div style="padding: 1rem; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center;">
                <div style="flex: 1;">
                    <strong>${escapeHtml(c.name)}</strong><br>
                    <small style="color: var(--text-3);">${c.phone || 'Sem telefone'} | ${c.surgery || 'Sem procedimento'}</small>
                </div>
                <div style="display: flex; gap: 0.5rem;">
                    <button class="btn btn-secondary btn-sm" onclick="editClient(${c.id})">Editar</button>
                    <button class="btn btn-danger btn-sm" onclick="deleteClient(${c.id})">Excluir</button>
                </div>
            </div>
        `).join('') : '<div class="list-empty"><div class="list-empty-icon"><i class="fas fa-users"></i></div><p>Nenhum cliente cadastrado</p></div>';

            document.getElementById('clientsList').innerHTML = html;
        }

        function openClientModal() {
            editingClientId = null;
            document.getElementById('clientModalTitle').textContent = 'Novo Cliente';
            document.getElementById('clientName').value = '';
            document.getElementById('clientPhone').value = '';
            document.getElementById('clientEmail').value = '';
            document.getElementById('clientBirthdate').value = '';
            document.getElementById('clientDocument').value = '';
            document.getElementById('clientSurgery').value = '';
            document.getElementById('clientDoctor').value = '';
            document.getElementById('clientSessions').value = '';
            document.getElementById('clientValue').value = '';
            document.getElementById('clientModal').classList.add('open');
        }

        function editClient(id) {
            const client = appData.clients.find(c => c.id === id);
            if (!client) return;

            editingClientId = id;
            document.getElementById('clientModalTitle').textContent = 'Editar Cliente';
            document.getElementById('clientName').value = client.name;
            document.getElementById('clientPhone').value = client.phone || '';
            document.getElementById('clientEmail').value = client.email || '';
            document.getElementById('clientBirthdate').value = client.birthdate || '';
            document.getElementById('clientDocument').value = client.document || '';
            document.getElementById('clientSurgery').value = client.surgery || '';
            document.getElementById('clientDoctor').value = client.doctor || '';
            document.getElementById('clientSessions').value = client.sessions || '';
            document.getElementById('clientValue').value = client.value || '';
            document.getElementById('clientModal').classList.add('open');
        }

        function saveClient() {
            const name = document.getElementById('clientName').value.trim();
            if (!name) {
                showToast('Nome é obrigatório', 'error');
                return;
            }

            const clientData = {
                name,
                phone: document.getElementById('clientPhone').value,
                email: document.getElementById('clientEmail').value,
                birthdate: document.getElementById('clientBirthdate').value,
                document: document.getElementById('clientDocument').value,
                surgery: document.getElementById('clientSurgery').value,
                doctor: document.getElementById('clientDoctor').value,
                sessions: parseInt(document.getElementById('clientSessions').value) || 0,
                value: parseFloat(document.getElementById('clientValue').value) || 0,
            };

            if (editingClientId) {
                const idx = appData.clients.findIndex(c => c.id === editingClientId);
                appData.clients[idx] = {...appData.clients[idx],
                    ...clientData
                };
            } else {
                appData.clients.push({
                    id: Date.now(),
                    userId: currentUser.id,
                    ...clientData,
                    createdAt: new Date().toISOString()
                });
            }

            saveData();
            renderClients();
            closeModal('clientModal');
            showToast('Cliente salvo com sucesso!', 'success');
        }

        function deleteClient(id) {
            if (confirm('Tem certeza que deseja excluir este cliente?')) {
                appData.clients = appData.clients.filter(c => c.id !== id);
                appData.appointments = appData.appointments.filter(a => a.clientId !== id);
                saveData();
                renderClients();
                showToast('Cliente excluído', 'success');
            }
        }

        // APPOINTMENTS
        let editingAppointmentId = null;

        function renderAppointments() {
            const appointments = appData.appointments.filter(a => a.userId === currentUser.id).sort((a, b) => b.date.localeCompare(a.date));
            const clients = appData.clients.filter(c => c.userId === currentUser.id);

            const html = appointments.length ? appointments.map(a => {
                        const client = clients.find(c => c.id === a.clientId);
                        return `
                <div style="padding: 1rem; border-bottom: 1px solid var(--border);">
                    <div style="display: flex; justify-content: space-between; align-items: start;">
                        <div style="flex: 1;">
                            <strong>${client ? escapeHtml(client.name) : 'Cliente'}</strong><br>
                            <small style="color: var(--text-3);">${formatDate(a.date)} às ${a.startTime || '--'} ${a.endTime ? '→ ' + a.endTime : ''}</small>
                            ${a.protocol ? `<br><span class="badge badge-pending">${escapeHtml(a.protocol)}</span>` : ''}
                        </div>
                        <div style="display: flex; gap: 0.5rem;">
                            <button class="btn btn-secondary btn-sm" onclick="editAppointment(${a.id})">Editar</button>
                            <button class="btn btn-danger btn-sm" onclick="deleteAppointment(${a.id})">Excluir</button>
                        </div>
                    </div>
                </div>
            `;
        }).join('') : '<div class="list-empty"><div class="list-empty-icon"><i class="fas fa-calendar"></i></div><p>Nenhum atendimento agendado</p></div>';
        
        document.getElementById('appointmentsList').innerHTML = html;
    }

    function openAppointmentModal() {
        editingAppointmentId = null;
        const clients = appData.clients.filter(c => c.userId === currentUser.id);
        const options = clients.map(c => `<option value="${c.id}">${escapeHtml(c.name)}</option>`).join('');
        document.getElementById('appointmentClient').innerHTML = `<option value="">Selecione um cliente...</option>${options}`;
        
        document.getElementById('appointmentModalTitle').textContent = 'Novo Atendimento';
        document.getElementById('appointmentClient').value = '';
        document.getElementById('appointmentDate').value = new Date().toISOString().split('T')[0];
        document.getElementById('appointmentStartTime').value = '';
        document.getElementById('appointmentEndTime').value = '';
        document.getElementById('appointmentProtocol').value = '';
        document.getElementById('appointmentNotes').value = '';
        document.getElementById('appointmentModal').classList.add('open');
    }

    function editAppointment(id) {
        const appointment = appData.appointments.find(a => a.id === id);
        if (!appointment) return;
        
        editingAppointmentId = id;
        const clients = appData.clients.filter(c => c.userId === currentUser.id);
        const options = clients.map(c => `<option value="${c.id}" ${c.id === appointment.clientId ? 'selected' : ''}>${escapeHtml(c.name)}</option>`).join('');
        document.getElementById('appointmentClient').innerHTML = `<option value="">Selecione um cliente...</option>${options}`;
        
        document.getElementById('appointmentModalTitle').textContent = 'Editar Atendimento';
        document.getElementById('appointmentClient').value = appointment.clientId;
        document.getElementById('appointmentDate').value = appointment.date;
        document.getElementById('appointmentStartTime').value = appointment.startTime || '';
        document.getElementById('appointmentEndTime').value = appointment.endTime || '';
        document.getElementById('appointmentProtocol').value = appointment.protocol || '';
        document.getElementById('appointmentNotes').value = appointment.notes || '';
        document.getElementById('appointmentModal').classList.add('open');
    }

    function saveAppointment() {
        const clientId = parseInt(document.getElementById('appointmentClient').value);
        const date = document.getElementById('appointmentDate').value;
        
        if (!clientId || !date) {
            showToast('Selecione cliente e data', 'error');
            return;
        }

        const appointmentData = {
            clientId,
            date,
            startTime: document.getElementById('appointmentStartTime').value,
            endTime: document.getElementById('appointmentEndTime').value,
            protocol: document.getElementById('appointmentProtocol').value,
            notes: document.getElementById('appointmentNotes').value,
        };

        if (editingAppointmentId) {
            const idx = appData.appointments.findIndex(a => a.id === editingAppointmentId);
            appData.appointments[idx] = { ...appData.appointments[idx], ...appointmentData };
        } else {
            appData.appointments.push({
                id: Date.now(),
                userId: currentUser.id,
                ...appointmentData,
                createdAt: new Date().toISOString()
            });
        }

        saveData();
        renderAppointments();
        closeModal('appointmentModal');
        showToast('Atendimento salvo com sucesso!', 'success');
    }

    function deleteAppointment(id) {
        if (confirm('Tem certeza?')) {
            appData.appointments = appData.appointments.filter(a => a.id !== id);
            saveData();
            renderAppointments();
            showToast('Atendimento excluído', 'success');
        }
    }

    // TRANSACTIONS
    let editingTransactionId = null;

    function renderTransactions() {
        const transactions = appData.transactions.filter(t => t.userId === currentUser.id).sort((a, b) => b.date.localeCompare(a.date));
        const clients = appData.clients.filter(c => c.userId === currentUser.id);
        
        const html = transactions.length ? transactions.map(t => {
            const client = clients.find(c => c.id === t.clientId);
            const isEntrada = t.type === 'entrada';
            return `
                <div style="padding: 1rem; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center;">
                    <div style="flex: 1;">
                        <strong>${escapeHtml(t.description)}</strong><br>
                        <small style="color: var(--text-3);">${formatDate(t.date)} ${client ? ' • ' + escapeHtml(client.name) : ''}</small>
                    </div>
                    <div style="text-align: right; display: flex; gap: 1rem; align-items: center;">
                        <span style="color: ${isEntrada ? 'var(--success)' : 'var(--danger)'}; font-weight: 600; font-size: 1.1rem;">
                            ${isEntrada ? '+' : '-'} ${formatMoney(t.amount)}
                        </span>
                        <button class="btn btn-danger btn-sm" onclick="deleteTransaction(${t.id})">Excluir</button>
                    </div>
                </div>
            `;
        }).join('') : '<div class="list-empty"><div class="list-empty-icon"><i class="fas fa-coins"></i></div><p>Nenhum lançamento</p></div>';
        
        document.getElementById('transactionsList').innerHTML = html;
    }

    function openTransactionModal() {
        editingTransactionId = null;
        const clients = appData.clients.filter(c => c.userId === currentUser.id);
        const options = clients.map(c => `<option value="${c.id}">${escapeHtml(c.name)}</option>`).join('');
        document.getElementById('transactionClient').innerHTML = `<option value="">Nenhum</option>${options}`;
        
        document.getElementById('transactionModalTitle').textContent = 'Novo Lançamento';
        document.getElementById('transactionType').value = 'entrada';
        document.getElementById('transactionDate').value = new Date().toISOString().split('T')[0];
        document.getElementById('transactionDescription').value = '';
        document.getElementById('transactionAmount').value = '';
        document.getElementById('transactionClient').value = '';
        document.getElementById('transactionModal').classList.add('open');
    }

    function saveTransaction() {
        const type = document.getElementById('transactionType').value;
        const date = document.getElementById('transactionDate').value;
        const description = document.getElementById('transactionDescription').value.trim();
        const amount = parseFloat(document.getElementById('transactionAmount').value);

        if (!date || !description || !amount) {
            showToast('Preencha todos os campos obrigatórios', 'error');
            return;
        }

        const transactionData = {
            type,
            date,
            description,
            amount,
            clientId: parseInt(document.getElementById('transactionClient').value) || null,
        };

        if (editingTransactionId) {
            const idx = appData.transactions.findIndex(t => t.id === editingTransactionId);
            appData.transactions[idx] = { ...appData.transactions[idx], ...transactionData };
        } else {
            appData.transactions.push({
                id: Date.now(),
                userId: currentUser.id,
                ...transactionData,
                createdAt: new Date().toISOString()
            });
        }

        saveData();
        renderTransactions();
        closeModal('transactionModal');
        showToast('Lançamento salvo com sucesso!', 'success');
    }

    function deleteTransaction(id) {
        if (confirm('Tem certeza?')) {
            appData.transactions = appData.transactions.filter(t => t.id !== id);
            saveData();
            renderTransactions();
            showToast('Lançamento excluído', 'success');
        }
    }

    // NOTES
    let editingNoteId = null;

    function renderNotes() {
        const notes = appData.notes.filter(n => n.userId === currentUser.id).sort((a, b) => b.date.localeCompare(a.date));
        
        const html = notes.length ? notes.map(n => `
            <div style="padding: 1rem; border-bottom: 1px solid var(--border);">
                <div style="display: flex; justify-content: space-between; align-items: start; margin-bottom: 0.5rem;">
                    <strong>${escapeHtml(n.title)}</strong>
                    <div style="display: flex; gap: 0.5rem;">
                        <button class="btn btn-secondary btn-sm" onclick="editNote(${n.id})">Editar</button>
                        <button class="btn btn-danger btn-sm" onclick="deleteNote(${n.id})">Excluir</button>
                    </div>
                </div>
                <small style="color: var(--text-3); display: block; margin-bottom: 0.5rem;">${formatDateTime(n.date)}</small>
                <p style="color: var(--text-2); font-size: 0.95rem; white-space: pre-wrap;">${escapeHtml(n.content)}</p>
            </div>
        `).join('') : '<div class="list-empty"><div class="list-empty-icon"><i class="fas fa-sticky-note"></i></div><p>Nenhuma anotação</p></div>';
        
        document.getElementById('notesList').innerHTML = html;
    }

    function openNoteModal() {
        editingNoteId = null;
        document.getElementById('noteModalTitle').textContent = 'Nova Anotação';
        document.getElementById('noteTitle').value = '';
        document.getElementById('noteDate').value = new Date().toISOString().slice(0, 16);
        document.getElementById('noteContent').value = '';
        document.getElementById('noteModal').classList.add('open');
    }

    function editNote(id) {
        const note = appData.notes.find(n => n.id === id);
        if (!note) return;
        
        editingNoteId = id;
        document.getElementById('noteModalTitle').textContent = 'Editar Anotação';
        document.getElementById('noteTitle').value = note.title;
        document.getElementById('noteDate').value = note.date;
        document.getElementById('noteContent').value = note.content;
        document.getElementById('noteModal').classList.add('open');
    }

    function saveNote() {
        const title = document.getElementById('noteTitle').value.trim();
        const date = document.getElementById('noteDate').value;
        const content = document.getElementById('noteContent').value.trim();

        if (!title || !date || !content) {
            showToast('Preencha todos os campos', 'error');
            return;
        }

        const noteData = { title, date, content };

        if (editingNoteId) {
            const idx = appData.notes.findIndex(n => n.id === editingNoteId);
            appData.notes[idx] = { ...appData.notes[idx], ...noteData };
        } else {
            appData.notes.push({
                id: Date.now(),
                userId: currentUser.id,
                ...noteData,
                createdAt: new Date().toISOString()
            });
        }

        saveData();
        renderNotes();
        closeModal('noteModal');
        showToast('Anotação salva com sucesso!', 'success');
    }

    function deleteNote(id) {
        if (confirm('Tem certeza?')) {
            appData.notes = appData.notes.filter(n => n.id !== id);
            saveData();
            renderNotes();
            showToast('Anotação excluída', 'success');
        }
    }

    // UTILS
    function closeModal(id) {
        document.getElementById(id).classList.remove('open');
    }

    function showToast(msg, type = 'success') {
        const container = document.getElementById('toastContainer');
        const toast = document.createElement('div');
        toast.className = `toast ${type}`;
        const icons = { success: 'fa-check-circle', error: 'fa-times-circle', info: 'fa-info-circle' };
        toast.innerHTML = `
            <i class="fas ${icons[type]} toast-icon"></i>
            <span>${escapeHtml(msg)}</span>
        `;
        container.appendChild(toast);
        setTimeout(() => toast.remove(), 3500);
    }

    function escapeHtml(str) {
        const div = document.createElement('div');
        div.textContent = str;
        return div.innerHTML;
    }

    function formatDate(dateStr) {
        const date = new Date(dateStr + 'T00:00:00');
        return new Intl.DateTimeFormat('pt-BR').format(date);
    }

    function formatDateTime(dateStr) {
        const date = new Date(dateStr);
        return new Intl.DateTimeFormat('pt-BR', { dateStyle: 'short', timeStyle: 'short' }).format(date);
    }

    function formatMoney(value) {
        return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(value);
    }

    function scrollToFeatures() {
        document.getElementById('featuresSection')?.scrollIntoView({ behavior: 'smooth' });
    }

    // INIT
    document.addEventListener('DOMContentLoaded', initApp);
    
    // Close modals on overlay click
    document.querySelectorAll('.modal-overlay').forEach(overlay => {
        overlay.addEventListener('click', (e) => {
            if (e.target === overlay) {
                overlay.classList.remove('open');
            }
        });
    });
    </script>

</body>

</html>~
