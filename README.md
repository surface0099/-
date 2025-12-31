# -
هزینه های خودرو
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#1e88e5">
  <meta name="description" content="سیستم جامع مدیریت نگهداری خودرو - ثبت تعمیرات، هشدارها و هزینه‌ها">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">
  <title>🚗 مدیریت خودرو</title>
  
  <!-- PWA Metadata اضافه شده -->
  <link rel="manifest" href="manifest.json">
  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🚗</text></svg>">
  <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🚗</text></svg>">
  <meta name="mobile-web-app-capable" content="yes">
  
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@vazirmatn/moon-fonts@2.0.0/dist/font-face.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  
  <style>
    :root {
      --primary: #1e88e5;
      --primary-dark: #1565c0;
      --primary-light: #e3f2fd;
      --secondary: #00acc1;
      --success: #4caf50;
      --warning: #ff9800;
      --danger: #f44336;
      --light: #f8f9fa;
      --dark: #263238;
      --gray: #607d8b;
      --border-radius: 16px;
      --border-radius-sm: 8px;
      --shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
      --shadow-lg: 0 8px 30px rgba(0, 0, 0, 0.12);
      --spacing-xs: 4px;
      --spacing-sm: 8px;
      --spacing-md: 16px;
      --spacing-lg: 24px;
      --spacing-xl: 32px;
      --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * {
      box-sizing: border-box;
      font-family: Vazirmatn, sans-serif;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: linear-gradient(135deg, #f5f7fa 0%, #e3f2fd 100%);
      color: var(--dark);
      line-height: 1.6;
      min-height: 100vh;
      padding-bottom: 80px;
    }

    /* هدر کرکره‌ای جذاب */
    #mainHeader {
      background: linear-gradient(135deg, 
        rgba(30, 136, 229, 0.95), 
        rgba(21, 101, 192, 0.95));
      color: white;
      padding: 18px 20px;
      text-align: center;
      box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 1000;
      backdrop-filter: blur(10px);
      transition: all 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      transform: translateY(0);
      border-radius: 0 0 25px 25px;
      max-height: 180px;
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, 0.2);
    }

    #mainHeader.collapsed {
      transform: translateY(-85%);
      max-height: 60px;
      padding: 8px 20px;
      border-radius: 0 0 20px 20px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
      background: linear-gradient(135deg, 
        rgba(30, 136, 229, 0.9), 
        rgba(21, 101, 192, 0.9));
    }

    #mainHeader.hidden {
      transform: translateY(-100%);
      opacity: 0;
      max-height: 0;
      padding: 0;
    }

    #mainHeader .header-content {
      display: flex;
      align-items: center;
      justify-content: space-between;
      max-width: 1200px;
      margin: 0 auto;
    }

    #mainHeader h1 {
      margin: 0;
      font-size: 1.5rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 10px;
      text-shadow: 0 2px 10px rgba(0,0,0,0.2);
    }

    #mainHeader p {
      margin: 4px 0 0;
      font-size: 0.85rem;
      opacity: 0.9;
    }

    .header-actions {
      display: flex;
      gap: 10px;
    }

    .header-btn {
      background: rgba(255, 255, 255, 0.15);
      color: white;
      border: none;
      border-radius: 12px;
      width: 45px;
      height: 45px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      position: relative;
      overflow: hidden;
    }

    .header-btn::before {
      content: '';
      position: absolute;
      top: 50%;
      left: 50%;
      width: 0;
      height: 0;
      background: rgba(255, 255, 255, 0.2);
      border-radius: 50%;
      transform: translate(-50%, -50%);
      transition: width 0.6s, height 0.6s;
    }

    .header-btn:hover::before {
      width: 120%;
      height: 120%;
    }

    .header-btn:hover {
      background: rgba(255, 255, 255, 0.25);
      transform: translateY(-3px) scale(1.05);
      box-shadow: 0 8px 25px rgba(255, 255, 255, 0.2);
    }

    .car-selector {
      margin: 15px auto 5px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      max-width: 800px;
    }

    .car-select {
      background: rgba(255, 255, 255, 0.15);
      color: white;
      border: 1px solid rgba(255, 255, 255, 0.3);
      border-radius: 12px;
      padding: 12px 20px;
      font-size: 0.95rem;
      cursor: pointer;
      min-width: 220px;
      transition: all 0.3s ease;
      backdrop-filter: blur(5px);
    }

    .car-select:hover {
      background: rgba(255, 255, 255, 0.25);
      border-color: rgba(255, 255, 255, 0.5);
      box-shadow: 0 4px 15px rgba(255, 255, 255, 0.1);
    }

    .car-select option {
      background: var(--primary-dark);
      color: white;
    }

    .add-car-btn {
      background: linear-gradient(135deg, 
        rgba(255, 255, 255, 0.2), 
        rgba(255, 255, 255, 0.1));
      color: white;
      border: 1px solid rgba(255, 255, 255, 0.3);
      border-radius: 12px;
      padding: 10px 20px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.9rem;
      transition: all 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      position: relative;
      overflow: hidden;
    }

    .add-car-btn::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, 
        transparent, 
        rgba(255, 255, 255, 0.2), 
        transparent);
      transition: left 0.6s;
    }

    .add-car-btn:hover::before {
      left: 100%;
    }

    .add-car-btn:hover {
      background: linear-gradient(135deg, 
        rgba(255, 255, 255, 0.3), 
        rgba(255, 255, 255, 0.2));
      transform: translateY(-2px);
      box-shadow: 0 8px 25px rgba(255, 255, 255, 0.15);
      border-color: rgba(255, 255, 255, 0.5);
    }

    /* نوار کشویی */
    .header-slider {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 30px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.3s ease;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 0 0 20px 20px;
      z-index: 1002;
    }

    .header-slider:hover {
      background: rgba(255, 255, 255, 0.2);
      height: 35px;
    }

    .header-slider-handle {
      width: 60px;
      height: 6px;
      background: rgba(255, 255, 255, 0.7);
      border-radius: 3px;
      transition: all 0.3s ease;
    }

    .header-slider:hover .header-slider-handle {
      background: white;
      width: 70px;
      height: 8px;
    }

    .header-slider i {
      font-size: 1.2rem;
      color: white;
      transition: transform 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      position: absolute;
      bottom: 5px;
    }

    #mainHeader.collapsed .header-slider i {
      transform: rotate(180deg);
    }

    /* دکمه هامبورگر شناور */
    .hamburger-btn {
      position: fixed;
      top: 15px;
      right: 15px;
      z-index: 1001;
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: white;
      border: none;
      border-radius: 50%;
      width: 50px;
      height: 50px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 4px 15px rgba(30, 136, 229, 0.4);
      transition: all 0.3s ease;
      animation: pulse 2s infinite;
    }

    .hamburger-btn:hover {
      transform: scale(1.1);
      box-shadow: 0 6px 20px rgba(30, 136, 229, 0.6);
    }

    @keyframes pulse {
      0% { box-shadow: 0 4px 15px rgba(30, 136, 229, 0.4); }
      50% { box-shadow: 0 4px 20px rgba(30, 136, 229, 0.7); }
      100% { box-shadow: 0 4px 15px rgba(30, 136, 229, 0.4); }
    }

    /* انیمیشن‌ها */
    @keyframes slideDown {
      from {
        opacity: 0;
        transform: translateY(-20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .header-content > *,
    .car-selector > * {
      animation: slideDown 0.5s ease forwards;
    }

    .header-content > *:nth-child(1) { animation-delay: 0.1s; }
    .header-content > *:nth-child(2) { animation-delay: 0.2s; }
    .car-selector > *:nth-child(1) { animation-delay: 0.3s; }
    .car-selector > *:nth-child(2) { animation-delay: 0.4s; }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    #mainHeader:not(.collapsed) .header-content > div {
      animation: fadeInUp 0.4s ease forwards;
    }

    .ripple {
      position: absolute;
      background: rgba(255, 255, 255, 0.7);
      border-radius: 50%;
      transform: scale(0);
      animation: ripple-animation 0.6s linear;
      width: 100px;
      height: 100px;
      margin-left: -50px;
      margin-top: -50px;
      pointer-events: none;
    }

    @keyframes ripple-animation {
      to {
        transform: scale(4);
        opacity: 0;
      }
    }

    #installButton {
      position: fixed;
      bottom: 20px;
      left: 20px;
      z-index: 1001;
      background: linear-gradient(135deg, var(--success), #2e7d32);
      color: white;
      border: none;
      border-radius: 50px;
      padding: 14px 28px;
      box-shadow: 0 6px 25px rgba(76, 175, 80, 0.3);
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 600;
      cursor: pointer;
      opacity: 0;
      transform: translateY(20px);
      transition: var(--transition);
      font-size: 0.95rem;
    }

    #installButton.show {
      opacity: 1;
      transform: translateY(0);
    }

    #installButton:hover {
      transform: translateY(-2px) scale(1.05);
      box-shadow: 0 8px 30px rgba(76, 175, 80, 0.4);
    }

    .main-container {
      max-width: 1200px;
      margin: 0 auto;
      padding: var(--spacing-lg);
      padding-top: calc(var(--spacing-lg) + 180px);
      transition: padding-top 0.5s ease;
    }

    #mainHeader.collapsed ~ .main-container {
      padding-top: calc(var(--spacing-lg) + 70px);
    }

    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: var(--spacing-md);
      margin-bottom: var(--spacing-xl);
    }

    .stat-card {
      background: white;
      border-radius: var(--border-radius);
      padding: var(--spacing-lg);
      box-shadow: var(--shadow);
      transition: var(--transition);
      border: 1px solid rgba(0, 0, 0, 0.05);
      position: relative;
      overflow: hidden;
    }

    .stat-card::before {
      content: '';
      position: absolute;
      top: 0;
      right: 0;
      width: 100%;
      height: 4px;
      background: linear-gradient(90deg, var(--primary), var(--secondary));
    }

    .stat-card:hover {
      transform: translateY(-5px);
      box-shadow: var(--shadow-lg);
    }

    .card-title {
      font-size: 1.1rem;
      font-weight: 600;
      margin-bottom: var(--spacing-md);
      color: var(--dark);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .stat-number {
      font-size: 2.8rem;
      font-weight: 800;
      margin: var(--spacing-sm) 0;
      line-height: 1;
    }

    .stat-icon {
      width: 60px;
      height: 60px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: var(--spacing-md);
      font-size: 1.8rem;
    }

    .stat-cost { background: linear-gradient(135deg, #e3f2fd, #bbdefb); color: var(--primary); }
    .stat-alert { background: linear-gradient(135deg, #fff3e0, #ffcc80); color: var(--warning); }
    .stat-pending { background: linear-gradient(135deg, #ffebee, #ffcdd2); color: var(--danger); }
    .stat-odo { background: linear-gradient(135deg, #e8f5e9, #c8e6c9); color: var(--success); }

    .urgent-alerts {
      margin-bottom: var(--spacing-xl);
    }

    .alert-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: var(--spacing-md);
      margin-top: var(--spacing-md);
    }

    .alert-card {
      background: white;
      border-radius: var(--border-radius-sm);
      padding: var(--spacing-md);
      box-shadow: var(--shadow);
      border-right: 4px solid;
      transition: var(--transition);
    }

    .alert-card:hover {
      transform: translateX(-4px);
    }

    .alert-card.danger { border-color: var(--danger); }
    .alert-card.warning { border-color: var(--warning); }
    .alert-card.info { border-color: var(--primary); }

    .alert-card-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 10px;
    }

    .alert-card-title {
      font-weight: 600;
      font-size: 1.1rem;
      margin-bottom: 4px;
    }

    .alert-card-desc {
      font-size: 0.9rem;
      color: var(--gray);
      line-height: 1.5;
    }

    .alert-time {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 20px;
      font-size: 0.8rem;
      font-weight: 600;
      margin-top: 8px;
    }

    .time-danger { background: #ffebee; color: var(--danger); }
    .time-warning { background: #fff3e0; color: var(--warning); }
    .time-info { background: #e3f2fd; color: var(--primary); }

    .tabs-container {
      background: white;
      border-radius: var(--border-radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      margin-bottom: var(--spacing-xl);
    }

    .tabs {
      display: flex;
      overflow-x: auto;
      padding: 0 var(--spacing-md);
      background: var(--primary-light);
      border-bottom: 2px solid rgba(0, 0, 0, 0.05);
    }

    .tab {
      padding: 18px 24px;
      cursor: pointer;
      border-bottom: 3px solid transparent;
      transition: var(--transition);
      white-space: nowrap;
      font-weight: 500;
      color: var(--dark);
      position: relative;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .tab.active {
      border-bottom-color: var(--primary);
      color: var(--primary);
      font-weight: 600;
      background: white;
    }

    .tab:hover:not(.active) {
      background: rgba(255, 255, 255, 0.7);
      color: var(--primary);
    }

    .tab-badge {
      background: var(--primary);
      color: white;
      font-size: 0.7rem;
      padding: 2px 8px;
      border-radius: 10px;
      margin-right: 5px;
    }

    .tab-content {
      display: none;
      padding: var(--spacing-xl);
      animation: fadeIn 0.3s ease;
    }

    .tab-content.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .form-container {
      max-width: 800px;
      margin: 0 auto;
    }

    .form-card {
      background: white;
      border-radius: var(--border-radius);
      padding: var(--spacing-xl);
      box-shadow: var(--shadow);
    }

    .input-group {
      margin-bottom: var(--spacing-lg);
    }

    .input-label {
      display: block;
      margin-bottom: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      color: var(--dark);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .input-field {
      width: 100%;
      padding: 16px;
      border: 2px solid #e0e0e0;
      border-radius: var(--border-radius-sm);
      font-size: 1rem;
      transition: var(--transition);
      background: white;
    }

    .input-field:focus {
      border-color: var(--primary);
      outline: none;
      box-shadow: 0 0 0 3px rgba(30, 136, 229, 0.1);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: var(--spacing-md);
      margin-bottom: var(--spacing-md);
    }

    .btn {
      padding: 14px 28px;
      border: none;
      border-radius: var(--border-radius-sm);
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      text-decoration: none;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: white;
    }

    .btn-primary:hover {
      background: linear-gradient(135deg, #1976d2, #0d47a1);
      transform: translateY(-2px);
      box-shadow: 0 4px 15px rgba(30, 136, 229, 0.3);
    }

    .btn-success {
      background: linear-gradient(135deg, var(--success), #2e7d32);
      color: white;
    }

    .btn-success:hover {
      background: linear-gradient(135deg, #43a047, #1b5e20);
      transform: translateY(-2px);
    }

    .btn-warning {
      background: linear-gradient(135deg, var(--warning), #ef6c00);
      color: white;
    }

    .btn-warning:hover {
      background: linear-gradient(135deg, #fb8c00, #e65100);
      transform: translateY(-2px);
    }

    .btn-danger {
      background: linear-gradient(135deg, var(--danger), #c62828);
      color: white;
    }

    .btn-danger:hover {
      background: linear-gradient(135deg, #e53935, #b71c1c);
      transform: translateY(-2px);
    }

    .btn-secondary {
      background: #f5f5f5;
      color: var(--dark);
      border: 1px solid #e0e0e0;
    }

    .btn-secondary:hover {
      background: #eeeeee;
      transform: translateY(-2px);
    }

    .button-group {
      display: flex;
      gap: var(--spacing-md);
      flex-wrap: wrap;
      margin-top: var(--spacing-xl);
    }

    .records-container {
      overflow-x: auto;
      border-radius: var(--border-radius-sm);
      box-shadow: var(--shadow);
    }

    .records-table {
      width: 100%;
      border-collapse: collapse;
      background: white;
    }

    .records-table th {
      background: linear-gradient(135deg, var(--primary-light), #e3f2fd);
      padding: 18px;
      text-align: right;
      font-weight: 600;
      color: var(--dark);
      border-bottom: 2px solid #e0e0e0;
      white-space: nowrap;
    }

    .records-table td {
      padding: 16px;
      border-bottom: 1px solid #f0f0f0;
      vertical-align: middle;
    }

    .records-table tr:hover {
      background: #fafafa;
    }

    .records-table tr:last-child td {
      border-bottom: none;
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 20px;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .badge-success { background: #e8f5e9; color: var(--success); }
    .badge-warning { background: #fff3e0; color: var(--warning); }
    .badge-danger { background: #ffebee; color: var(--danger); }
    .badge-info { background: #e3f2fd; color: var(--primary); }

    .filter-container {
      display: flex;
      gap: var(--spacing-sm);
      flex-wrap: wrap;
      margin-bottom: var(--spacing-lg);
      padding: var(--spacing-md);
      background: white;
      border-radius: var(--border-radius-sm);
      box-shadow: var(--shadow);
    }

    .filter-btn {
      padding: 10px 20px;
      border-radius: 20px;
      background: #f5f5f5;
      border: 1px solid #e0e0e0;
      cursor: pointer;
      transition: var(--transition);
      font-size: 0.9rem;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .filter-btn.active {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: white;
      border-color: var(--primary);
    }

    .filter-btn:hover:not(.active) {
      background: #eeeeee;
      transform: translateY(-2px);
    }

    .empty-state {
      text-align: center;
      padding: var(--spacing-xl);
      color: var(--gray);
    }

    .empty-icon {
      font-size: 4rem;
      margin-bottom: var(--spacing-md);
      opacity: 0.3;
    }

    .report-stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: var(--spacing-md);
      margin: var(--spacing-xl) 0;
    }

    .report-stat {
      background: white;
      border-radius: var(--border-radius-sm);
      padding: var(--spacing-lg);
      box-shadow: var(--shadow);
      text-align: center;
    }

    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.5);
      backdrop-filter: blur(5px);
      z-index: 2000;
      align-items: center;
      justify-content: center;
      animation: fadeIn 0.3s ease;
      padding: var(--spacing-md);
    }

    .modal-content {
      background: white;
      width: 100%;
      max-width: 500px;
      border-radius: var(--border-radius);
      padding: var(--spacing-xl);
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
      animation: slideUp 0.3s ease;
    }

    @keyframes slideUp {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: var(--spacing-lg);
      padding-bottom: var(--spacing-md);
      border-bottom: 2px solid #f0f0f0;
    }

    .modal-header h3 {
      color: var(--primary);
      margin: 0;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .close-modal {
      font-size: 2rem;
      cursor: pointer;
      color: var(--gray);
      transition: var(--transition);
      line-height: 1;
      width: 40px;
      height: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
    }

    .close-modal:hover {
      background: #f5f5f5;
      color: var(--danger);
    }

    .notification {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: white;
      padding: var(--spacing-lg);
      border-radius: var(--border-radius-sm);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      z-index: 1002;
      display: flex;
      align-items: center;
      gap: 16px;
      opacity: 0;
      transform: translateX(100%);
      transition: var(--transition);
      max-width: 400px;
    }

    .notification.show {
      opacity: 1;
      transform: translateX(0);
    }

    .notification.success {
      border-right: 4px solid var(--success);
    }

    .notification.warning {
      border-right: 4px solid var(--warning);
    }

    .notification.danger {
      border-right: 4px solid var(--danger);
    }

    .notification.info {
      border-right: 4px solid var(--primary);
    }

    .notification-icon {
      font-size: 2rem;
      flex-shrink: 0;
    }

    .settings-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: var(--spacing-lg);
    }

    .settings-card {
      background: white;
      border-radius: var(--border-radius-sm);
      padding: var(--spacing-lg);
      box-shadow: var(--shadow);
    }

    .app-info {
      margin-top: var(--spacing-xl);
      padding: var(--spacing-lg);
      background: linear-gradient(135deg, var(--primary-light), #e3f2fd);
      border-radius: var(--border-radius-sm);
    }

    .cars-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: var(--spacing-md);
      margin-top: var(--spacing-lg);
    }

    .car-card {
      background: white;
      border-radius: var(--border-radius-sm);
      padding: var(--spacing-lg);
      box-shadow: var(--shadow);
      border: 2px solid transparent;
      transition: var(--transition);
      position: relative;
    }

    .car-card.active {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .car-card:hover {
      transform: translateY(-5px);
      box-shadow: var(--shadow-lg);
    }

    .car-card-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }

    .car-card-icon {
      width: 50px;
      height: 50px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 1.5rem;
    }

    .car-card-title {
      font-size: 1.2rem;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .car-card-subtitle {
      font-size: 0.9rem;
      color: var(--gray);
    }

    .car-card-stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 15px;
    }

    .car-stat {
      text-align: center;
      padding: 10px;
      background: #f8f9fa;
      border-radius: 8px;
    }

    .car-stat-value {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--primary);
    }

    .car-stat-label {
      font-size: 0.8rem;
      color: var(--gray);
      margin-top: 4px;
    }

    .car-card-actions {
      display: flex;
      gap: 8px;
      margin-top: 15px;
    }

    .car-action-btn {
      flex: 1;
      padding: 8px 12px;
      border: none;
      border-radius: 6px;
      font-size: 0.85rem;
      cursor: pointer;
      transition: var(--transition);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    .car-action-btn.select {
      background: var(--primary);
      color: white;
    }

    .car-action-btn.edit {
      background: #f5f5f5;
      color: var(--dark);
    }

    .car-action-btn.delete {
      background: #ffebee;
      color: var(--danger);
    }

    .custom-types-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
      gap: var(--spacing-sm);
      margin-top: var(--spacing-md);
    }

    .type-tag {
      background: white;
      border: 2px solid #e0e0e0;
      border-radius: var(--border-radius-sm);
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      transition: var(--transition);
    }

    .type-tag:hover {
      border-color: var(--primary);
      transform: translateY(-2px);
    }

    .type-tag-text {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 500;
    }

    .type-tag-remove {
      color: var(--gray);
      cursor: pointer;
      transition: var(--transition);
      padding: 4px;
      border-radius: 4px;
    }

    .type-tag-remove:hover {
      color: var(--danger);
      background: #ffebee;
    }

    @media (max-width: 768px) {
      .main-container {
        padding: var(--spacing-md);
        padding-top: calc(var(--spacing-md) + 160px);
      }
      
      #mainHeader.collapsed ~ .main-container {
        padding-top: calc(var(--spacing-md) + 60px);
      }
      
      #mainHeader {
        max-height: 160px;
        padding: 15px;
        border-radius: 0 0 20px 20px;
      }
      
      #mainHeader.collapsed {
        transform: translateY(-80%);
        max-height: 50px;
        border-radius: 0 0 15px 15px;
      }
      
      #mainHeader h1 {
        font-size: 1.2rem;
      }
      
      .header-content {
        flex-direction: column;
        gap: 10px;
      }
      
      .header-actions {
        justify-content: center;
      }
      
      .car-selector {
        flex-direction: column;
        gap: 8px;
      }
      
      .car-select {
        width: 100%;
        min-width: unset;
      }
      
      .hamburger-btn {
        display: flex;
      }
      
      .header-slider {
        height: 25px;
      }
      
      .header-slider-handle {
        width: 50px;
        height: 5px;
      }
      
      .dashboard {
        grid-template-columns: 1fr;
        gap: var(--spacing-md);
      }
      
      .tab {
        padding: 14px 16px;
        font-size: 0.9rem;
      }
      
      .tab-content {
        padding: var(--spacing-lg);
      }
      
      .form-grid {
        grid-template-columns: 1fr;
      }
      
      .button-group {
        flex-direction: column;
      }
      
      .button-group .btn {
        width: 100%;
        justify-content: center;
      }
      
      .records-table {
        font-size: 0.85rem;
      }
      
      .records-table th,
      .records-table td {
        padding: 12px 8px;
      }
      
      .cars-grid {
        grid-template-columns: 1fr;
      }
      
      #installButton {
        bottom: 80px;
        left: 50%;
        transform: translateX(-50%) translateY(20px);
        font-size: 0.9rem;
        padding: 12px 24px;
      }
      
      #installButton.show {
        transform: translateX(-50%) translateY(0);
      }
    }

    @media (max-width: 480px) {
      .tabs {
        padding: 0 var(--spacing-sm);
      }
      
      .tab {
        padding: 12px 10px;
        font-size: 0.85rem;
      }
      
      .alert-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <!-- دکمه هامبورگر شناور -->
  <button class="hamburger-btn" onclick="toggleHeader()" id="hamburgerBtn">
    <i class="fas fa-bars"></i>
  </button>

  <header id="mainHeader">
    <div class="header-content">
      <div class="title-section">
        <div>
          <h1>🚗 <span id="appTitle">مدیریت خودرو</span></h1>
          <p id="appSubtitle">انتخاب خودرو</p>
        </div>
      </div>
      <div class="header-actions">
        <button class="header-btn" onclick="showNotification('🔔 هشدار: سرویس‌های نزدیک موعد دارید', 'warning')">
          <i class="fas fa-bell"></i>
        </button>
        <button class="header-btn" onclick="backupData()">
          <i class="fas fa-download"></i>
        </button>
        <button class="header-btn" onclick="toggleHeader()">
          <i class="fas fa-chevron-up"></i>
        </button>
      </div>
    </div>
    
    <div class="car-selector">
      <select class="car-select" id="carSelect" onchange="changeCar()">
        <!-- خودروها اینجا لود می‌شوند -->
      </select>
      <button class="add-car-btn" onclick="showAddCarModal()">
        <i class="fas fa-plus"></i> افزودن خودرو
      </button>
    </div>
    
    <!-- نوار کشویی پایین هدر -->
    <div class="header-slider" onclick="toggleHeader()">
      <div class="header-slider-handle"></div>
      <i class="fas fa-chevron-down"></i>
    </div>
  </header>

  <div class="main-container">
    <div class="dashboard">
      <div class="stat-card">
        <div class="stat-icon stat-cost">
          <i class="fas fa-money-bill-wave"></i>
        </div>
        <div class="stat-number" id="totalCost">0</div>
        <div class="stat-label">کل هزینه‌ها (تومان)</div>
      </div>
      
      <div class="stat-card">
        <div class="stat-icon stat-alert">
          <i class="fas fa-bell"></i>
        </div>
        <div class="stat-number warning" id="alertCount">0</div>
        <div class="stat-label">هشدارهای فعال</div>
      </div>
      
      <div class="stat-card">
        <div class="stat-icon stat-pending">
          <i class="fas fa-exclamation-triangle"></i>
        </div>
        <div class="stat-number danger" id="pendingCount">0</div>
        <div class="stat-label">تعمیرات عقب‌افتاده</div>
      </div>
      
      <div class="stat-card">
        <div class="stat-icon stat-odo">
          <i class="fas fa-tachometer-alt"></i>
        </div>
        <div class="stat-number" id="lastOdo">0</div>
        <div class="stat-label">کارکرد فعلی (کیلومتر)</div>
      </div>
    </div>

    <div id="urgentAlerts" class="urgent-alerts" style="display: none;">
      <div class="card-title">
        <i class="fas fa-exclamation-circle"></i> هشدارهای فوری
        <span class="badge badge-danger" id="urgentAlertsCount">0</span>
      </div>
      <div class="alert-grid" id="urgentAlertsList">
        <!-- هشدارهای فوری اینجا نمایش داده می‌شوند -->
      </div>
    </div>

    <div class="tabs-container">
      <div class="tabs">
        <div class="tab active" onclick="switchTab('add')">
          <i class="fas fa-plus-circle"></i> ثبت جدید
        </div>
        <div class="tab" onclick="switchTab('list')">
          <i class="fas fa-list"></i> لیست سوابق
          <span class="tab-badge" id="recordsBadge">0</span>
        </div>
        <div class="tab" onclick="switchTab('alerts')">
          <i class="fas fa-clock"></i> هشدارها
          <span class="tab-badge" id="alertsBadge">0</span>
        </div>
        <div class="tab" onclick="switchTab('reports')">
          <i class="fas fa-chart-bar"></i> گزارش‌ها
        </div>
        <div class="tab" onclick="switchTab('cars')">
          <i class="fas fa-car"></i> خودروها
        </div>
        <div class="tab" onclick="switchTab('settings')">
          <i class="fas fa-cog"></i> تنظیمات
        </div>
      </div>

      <div id="add" class="tab-content active">
        <div class="form-container">
          <div class="form-card">
            <h2 class="card-title" style="margin-bottom: var(--spacing-xl);">
              <i class="fas fa-plus-circle"></i> ثبت سرویس/تعمیر جدید
            </h2>
            
            <div class="form-grid">
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-wrench"></i>
                  نوع سرویس *
                </label>
                <select class="input-field" id="serviceType" onchange="toggleCustomTypeField()">
                  <option value="">-- انتخاب کنید --</option>
                  <option value="روغن موتور">🛢️ روغن موتور</option>
                  <option value="لاستیک">🚗 لاستیک</option>
                  <option value="ترمز">🛑 ترمز</option>
                  <option value="تسمه تایم">⚙️ تسمه تایم</option>
                  <option value="فیلترها">🌫️ فیلترها</option>
                  <option value="بیمه">📄 بیمه</option>
                  <option value="معاینه فنی">🔧 معاینه فنی</option>
                  <option value="تعمیرات اساسی">🔨 تعمیرات اساسی</option>
                  <option value="سایر">➕ سایر (تعریف جدید)</option>
                </select>
              </div>
              
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-tools"></i>
                  قطعه/خدمت *
                </label>
                <input type="text" class="input-field" id="itemName" placeholder="مثال: روغن موتور 10W40">
              </div>
            </div>
            
            <div id="customTypeContainer" class="input-group" style="display: none;">
              <label class="input-label">
                <i class="fas fa-plus"></i>
                نوع سرویس سفارشی
              </label>
              <div style="display: flex; gap: var(--spacing-sm);">
                <input type="text" class="input-field" id="customServiceType" placeholder="نام نوع جدید (مثال: تنظیم فرمان)">
                <button class="btn btn-success" onclick="addCustomServiceType()" style="white-space: nowrap;">
                  <i class="fas fa-plus"></i> افزودن
                </button>
              </div>
            </div>
            
            <div class="form-grid">
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-calendar-alt"></i>
                  تاریخ انجام *
                </label>
                <input type="date" class="input-field" id="serviceDate">
              </div>
              
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-tachometer-alt"></i>
                  کارکرد خودرو (کیلومتر) *
                </label>
                <input type="number" class="input-field" id="odometer" placeholder="کارکرد فعلی">
              </div>
              
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-money-bill-wave"></i>
                  هزینه (تومان) *
                </label>
                <input type="number" class="input-field" id="cost" placeholder="مثال: 150000">
              </div>
            </div>
            
            <div class="input-group">
              <label class="input-label">
                <i class="fas fa-redo"></i>
                تکرار سرویس
              </label>
              <select class="input-field" id="repeatType" onchange="toggleRepeatFields()">
                <option value="none">⏹️ بدون تکرار</option>
                <option value="km">🛣️ بر اساس کارکرد (کیلومتر)</option>
                <option value="time">📅 بر اساس زمان (ماه)</option>
                <option value="both">🔄 کارکرد و زمان</option>
              </select>
            </div>
            
            <div class="form-grid" id="repeatFields" style="display: none;">
              <div class="input-group" id="repeatKmContainer">
                <label class="input-label">
                  <i class="fas fa-road"></i>
                  تکرار بعد از (کیلومتر)
                </label>
                <input type="number" class="input-field" id="repeatKm" placeholder="مثال: 10000">
              </div>
              
              <div class="input-group" id="repeatMonthContainer">
                <label class="input-label">
                  <i class="fas fa-calendar"></i>
                  تکرار بعد از (ماه)
                </label>
                <input type="number" class="input-field" id="repeatMonth" placeholder="مثال: 6">
              </div>
            </div>
            
            <div class="input-group" id="nextDateContainer" style="display: none;">
              <label class="input-label">
                <i class="fas fa-clock"></i>
                تاریخ نوبت بعدی
              </label>
              <input type="date" class="input-field" id="nextDate">
            </div>
            
            <div class="input-group">
              <label class="input-label">
                <i class="fas fa-file-alt"></i>
                توضیحات
              </label>
              <textarea class="input-field" id="description" rows="4" placeholder="جزئیات بیشتر..."></textarea>
            </div>
            
            <div class="button-group">
              <button class="btn btn-primary" onclick="addMaintenanceRecord()">
                <i class="fas fa-save"></i> ذخیره سرویس
              </button>
              <button class="btn btn-secondary" onclick="clearForm()">
                <i class="fas fa-eraser"></i> پاک کردن فرم
              </button>
            </div>
            
            <div class="button-group" style="margin-top: var(--spacing-lg);">
              <button class="btn btn-warning" onclick="quickAdd('روغن موتور')">
                <i class="fas fa-oil-can"></i> ثبت سریع روغن
              </button>
              <button class="btn btn-warning" onclick="quickAdd('لاستیک')">
                <i class="fas fa-tire"></i> ثبت سریع لاستیک
              </button>
              <button class="btn btn-warning" onclick="quickAdd('بیمه')">
                <i class="fas fa-file-contract"></i> ثبت سریع بیمه
              </button>
            </div>
          </div>
        </div>
      </div>

      <div id="list" class="tab-content">
        <div class="form-container">
          <div class="form-card">
            <div class="card-title" style="margin-bottom: var(--spacing-xl);">
              <i class="fas fa-list"></i> لیست سوابق نگهداری
              <span class="badge badge-info" id="recordsCount">0 رکورد</span>
            </div>
            
            <div class="filter-container">
              <button class="filter-btn active" onclick="filterRecords('all')">
                <i class="fas fa-layer-group"></i> همه
              </button>
              <button class="filter-btn" onclick="filterRecords('روغن موتور')">
                <i class="fas fa-oil-can"></i> روغن موتور
              </button>
              <button class="filter-btn" onclick="filterRecords('لاستیک')">
                <i class="fas fa-tire"></i> لاستیک
              </button>
              <button class="filter-btn" onclick="filterRecords('ترمز')">
                <i class="fas fa-stop-circle"></i> ترمز
              </button>
              <button class="filter-btn" onclick="filterRecords('بیمه')">
                <i class="fas fa-file-contract"></i> بیمه
              </button>
              <button class="filter-btn" onclick="filterRecords('سایر')">
                <i class="fas fa-cogs"></i> سایر
              </button>
            </div>
            
            <div class="records-container">
              <table class="records-table">
                <thead>
                  <tr>
                    <th>نوع</th>
                    <th>قطعه/خدمت</th>
                    <th>تاریخ</th>
                    <th>کارکرد</th>
                    <th>هزینه</th>
                    <th>وضعیت</th>
                    <th>عملیات</th>
                  </tr>
                </thead>
                <tbody id="recordsBody">
                  <!-- رکوردها اینجا نمایش داده می‌شوند -->
                </tbody>
              </table>
            </div>
            
            <div id="emptyRecords" class="empty-state" style="display: none;">
              <div class="empty-icon">
                <i class="fas fa-clipboard-list"></i>
              </div>
              <h3>📭 هیچ سابقه‌ای ثبت نشده است</h3>
              <p>برای شروع، اولین سرویس خودرو خود را ثبت کنید.</p>
              <button class="btn btn-primary" onclick="switchTab('add')" style="margin-top: var(--spacing-lg);">
                <i class="fas fa-plus-circle"></i> ثبت اولین سرویس
              </button>
            </div>
          </div>
        </div>
      </div>

      <div id="alerts" class="tab-content">
        <div class="form-container">
          <div class="form-card">
            <div class="card-title" style="margin-bottom: var(--spacing-xl);">
              <i class="fas fa-clock"></i> هشدارهای نوبت بعدی
              <span class="badge badge-warning" id="totalAlertsCount">0</span>
            </div>
            
            <div class="alert-grid" id="alertsList">
              <!-- هشدارها اینجا نمایش داده می‌شوند -->
            </div>
            
            <div id="emptyAlerts" class="empty-state" style="display: none;">
              <div class="empty-icon">
                <i class="fas fa-bell-slash"></i>
              </div>
              <h3>✅ هیچ هشدار فعالی وجود ندارد</h3>
              <p>همه سرویس‌ها به موقع انجام شده‌اند یا سرویس‌های ثبت شده دارای زمان‌بندی نیستند.</p>
            </div>
          </div>
        </div>
      </div>

      <div id="reports" class="tab-content">
        <div class="form-container">
          <div class="form-card">
            <div class="card-title" style="margin-bottom: var(--spacing-xl);">
              <i class="fas fa-chart-bar"></i> گزارش‌ها و خروجی داده
            </div>
            
            <div class="form-grid">
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-calendar"></i>
                  از تاریخ
                </label>
                <input type="date" class="input-field" id="reportFrom">
              </div>
              
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-calendar"></i>
                  تا تاریخ
                </label>
                <input type="date" class="input-field" id="reportTo">
              </div>
              
              <div class="input-group">
                <label class="input-label">
                  <i class="fas fa-filter"></i>
                  نوع سرویس
                </label>
                <select class="input-field" id="reportType">
                  <option value="all">همه انواع</option>
                  <option value="روغن موتور">روغن موتور</option>
                  <option value="لاستیک">لاستیک</option>
                  <option value="ترمز">ترمز</option>
                  <option value="بیمه">بیمه</option>
                  <option value="سایر">سایر</option>
                </select>
              </div>
            </div>
            
            <div class="button-group">
              <button class="btn btn-success" onclick="generateReport()">
                <i class="fas fa-chart-pie"></i> ایجاد گزارش
              </button>
              <button class="btn btn-primary" onclick="exportToExcel()">
                <i class="fas fa-file-excel"></i> خروجی Excel
              </button>
              <button class="btn btn-secondary" onclick="exportToCSV()">
                <i class="fas fa-file-csv"></i> خروجی CSV
              </button>
            </div>
            
            <div class="button-group" style="margin-top: var(--spacing-md);">
              <button class="btn btn-warning" onclick="backupData()">
                <i class="fas fa-download"></i> پشتیبان‌گیری
              </button>
              <button class="btn btn-secondary" onclick="restoreData()">
                <i class="fas fa-upload"></i> بازیابی داده
              </button>
            </div>
            
            <div id="reportResults" style="margin-top: var(--spacing-xl);"></div>
          </div>
        </div>
      </div>

      <div id="cars" class="tab-content">
        <div class="form-container">
          <div class="form-card">
            <div class="card-title" style="margin-bottom: var(--spacing-xl);">
              <i class="fas fa-car"></i> مدیریت خودروها
            </div>
            
            <div class="cars-grid" id="carsList">
              <!-- خودروها اینجا نمایش داده می‌شوند -->
            </div>
            
            <div class="button-group" style="margin-top: var(--spacing-xl);">
              <button class="btn btn-primary" onclick="showAddCarModal()">
                <i class="fas fa-plus"></i> افزودن خودرو جدید
              </button>
            </div>
          </div>
        </div>
      </div>

      <div id="settings" class="tab-content">
        <div class="form-container">
          <div class="form-card">
            <div class="card-title" style="margin-bottom: var(--spacing-xl);">
              <i class="fas fa-cog"></i> تنظیمات و سفارشی‌سازی
            </div>
            
            <div class="settings-grid">
              <div>
                <div class="input-group">
                  <label class="input-label">
                    <i class="fas fa-plus-circle"></i>
                    مدیریت انواع سرویس سفارشی
                  </label>
                  <div style="display: flex; gap: var(--spacing-sm); margin-bottom: var(--spacing-md);">
                    <input type="text" class="input-field" id="newCustomType" placeholder="نام نوع جدید (مثال: تنظیم فرمان)">
                    <button class="btn btn-success" onclick="addNewCustomType()" style="white-space: nowrap;">
                      <i class="fas fa-plus"></i> افزودن
                    </button>
                  </div>
                  
                  <div class="custom-types-grid" id="customTypesList">
                    <!-- انواع سفارشی اینجا نمایش داده می‌شوند -->
                  </div>
                </div>
              </div>
            </div>
            
            <div class="button-group" style="margin-top: var(--spacing-xl);">
              <button class="btn btn-danger" onclick="clearAllData()">
                <i class="fas fa-trash"></i> حذف همه داده‌ها
              </button>
            </div>
            
            <div class="app-info">
              <h4><i class="fas fa-info-circle"></i> اطلاعات اپلیکیشن</h4>
              <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: var(--spacing-md);">
                <div>
                  <p><strong>نسخه:</strong> ۳.۰</p>
                  <p><strong>تعداد خودروها:</strong> <span id="appCarsCount">0</span> دستگاه</p>
                </div>
                <div>
                  <p><strong>کل سوابق:</strong> <span id="appRecordsCount">0</span> مورد</p>
                  <p><strong>وضعیت PWA:</strong> <span id="pwaStatus">فعال</span></p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <button id="installButton" style="display: none;">
    <i class="fas fa-download"></i> نصب اپلیکیشن
  </button>

  <div id="infoModal" class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3><i class="fas fa-info-circle"></i> جزئیات سرویس</h3>
        <span class="close-modal" onclick="closeModal()">&times;</span>
      </div>
      <div id="modalBody" style="line-height: 1.8;"></div>
      <div class="button-group" style="margin-top: var(--spacing-lg);">
        <button class="btn btn-secondary" onclick="closeModal()">
          <i class="fas fa-times"></i> بستن
        </button>
      </div>
    </div>
  </div>

  <div id="addCarModal" class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3><i class="fas fa-plus-circle"></i> افزودن خودرو جدید</h3>
        <span class="close-modal" onclick="closeAddCarModal()">&times;</span>
      </div>
      <div class="input-group">
        <label class="input-label">
          <i class="fas fa-car"></i>
          نام خودرو *
        </label>
        <input type="text" class="input-field" id="carNameInput" placeholder="مثال: پراید ۱۳۹۵">
      </div>
      
      <div class="input-group">
        <label class="input-label">
          <i class="fas fa-hashtag"></i>
          شماره پلاک *
        </label>
        <input type="text" class="input-field" id="carPlateInput" placeholder="مثال: ۱۱ب ۱۲۳ ایران">
      </div>
      
      <div class="input-group">
        <label class="input-label">
          <i class="fas fa-tachometer-alt"></i>
          کارکرد فعلی (کیلومتر)
        </label>
        <input type="number" class="input-field" id="carOdometerInput" placeholder="کارکرد فعلی" value="0">
      </div>
      
      <div class="input-group">
        <label class="input-label">
          <i class="fas fa-car-side"></i>
          مدل خودرو
        </label>
        <input type="text" class="input-field" id="carModelInput" placeholder="مثال: پراید ۱۳۱">
      </div>
      
      <div class="button-group">
        <button class="btn btn-success" onclick="addCar()">
          <i class="fas fa-check"></i> افزودن خودرو
        </button>
        <button class="btn btn-secondary" onclick="closeAddCarModal()">
          <i class="fas fa-times"></i> لغو
        </button>
      </div>
    </div>
  </div>

  <div id="restoreModal" class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3><i class="fas fa-file-import"></i> بازیابی داده از پشتیبان</h3>
        <span class="close-modal" onclick="closeRestoreModal()">&times;</span>
      </div>
      <p>محتویات فایل پشتیبان را در کادر زیر قرار دهید:</p>
      <textarea class="input-field" id="backupDataInput" rows="8" style="margin: 15px 0;"></textarea>
      <div class="button-group">
        <button class="btn btn-success" onclick="importBackupData()">
          <i class="fas fa-check"></i> بازیابی داده
        </button>
        <button class="btn btn-secondary" onclick="closeRestoreModal()">
          <i class="fas fa-times"></i> لغو
        </button>
      </div>
    </div>
  </div>

  <div id="notification" class="notification">
    <div class="notification-icon">
      <i class="fas fa-check-circle"></i>
    </div>
    <div>
      <span id="notificationMessage"></span>
    </div>
  </div>

  <script>
    // ساختار داده‌ها
    let cars = JSON.parse(localStorage.getItem('cars') || '[]');
    let maintenanceRecords = JSON.parse(localStorage.getItem('maintenanceRecords') || '[]');
    let customServiceTypes = JSON.parse(localStorage.getItem('customServiceTypes') || '[]');
    let currentFilter = 'all';
    let currentCarId = localStorage.getItem('currentCarId') || null;
    
    // کنترل هدر
    let lastScrollTop = 0;
    let headerState = 'expanded'; // expanded, collapsed, hidden
    let autoHideTimeout;
    const header = document.getElementById('mainHeader');
    const hamburgerBtn = document.getElementById('hamburgerBtn');
    
    // PWA Installation
    let deferredPrompt;
    const installButton = document.getElementById('installButton');
    
    // Service Worker Registration
    if ('serviceWorker' in navigator) {
      // ساخت یک Service Worker ساده
      const swCode = `
        const CACHE_NAME = 'car-maintenance-v3.0';
        
        self.addEventListener('install', event => {
          event.waitUntil(
            caches.open(CACHE_NAME)
              .then(cache => {
                return cache.addAll([
                  '/',
                  '/index.html'
                ]);
              })
          );
        });
        
        self.addEventListener('fetch', event => {
          event.respondWith(
            fetch(event.request)
              .catch(() => {
                return caches.match(event.request);
              })
          );
        });
      `;
      
      const blob = new Blob([swCode], { type: 'application/javascript' });
      const swURL = URL.createObjectURL(blob);
      
      window.addEventListener('load', () => {
        navigator.serviceWorker.register(swURL)
          .then(registration => {
            console.log('ServiceWorker ثبت شد:', registration.scope);
            document.getElementById('pwaStatus').textContent = 'فعال';
          })
          .catch(error => {
            console.log('خطا در ثبت ServiceWorker:', error);
            document.getElementById('pwaStatus').textContent = 'غیرفعال';
          });
      });
    }
    
    // رویداد PWA
    window.addEventListener('beforeinstallprompt', (e) => {
      console.log('beforeinstallprompt رویداد فعال شد');
      e.preventDefault();
      deferredPrompt = e;
      
      // نمایش دکمه نصب
      setTimeout(() => {
        installButton.style.display = 'flex';
        installButton.classList.add('show');
      }, 2000);
      
      // رویداد کلیک دکمه نصب
      installButton.addEventListener('click', async () => {
        if (!deferredPrompt) return;
        
        deferredPrompt.prompt();
        
        const { outcome } = await deferredPrompt.userChoice;
        
        if (outcome === 'accepted') {
          console.log('کاربر نصب را پذیرفت');
          installButton.style.display = 'none';
          showNotification('✅ برنامه با موفقیت نصب شد!', 'success');
        } else {
          console.log('کاربر نصب را رد کرد');
          showNotification('نصب لغو شد. می‌توانید بعداً نصب کنید.', 'warning');
        }
        
        deferredPrompt = null;
      });
    });
    
    window.addEventListener('appinstalled', () => {
      console.log('PWA نصب شد');
      installButton.style.display = 'none';
      document.getElementById('pwaStatus').textContent = 'نصب شده';
    });
    
    // بارگذاری اولیه
    document.addEventListener('DOMContentLoaded', function() {
      console.log('برنامه بارگذاری شد');
      initApp();
      checkAlerts();
    });
    
    function initApp() {
      console.log('آغاز مقداردهی اولیه برنامه');
      
      // اگر خودرویی وجود ندارد، یک خودروی پیش‌فرض ایجاد کن
      if (cars.length === 0) {
        console.log('ایجاد خودروی پیش‌فرض...');
        const defaultCar = {
          id: Date.now().toString(),
          name: 'خودروی من',
          plate: '۱۱ب ۱۲۳ ایران',
          model: 'پراید',
          odometer: 0,
          createdAt: new Date().toISOString()
        };
        cars.push(defaultCar);
        localStorage.setItem('cars', JSON.stringify(cars));
        console.log('خودروی پیش‌فرض ایجاد شد:', defaultCar);
      }
      
      if (!currentCarId && cars.length > 0) {
        currentCarId = cars[0].id;
        localStorage.setItem('currentCarId', currentCarId);
        console.log('خودروی جاری تنظیم شد:', currentCarId);
      }
      
      // مقداردهی هدر
      initHeader();
      
      // بارگذاری خودروها
      loadCars();
      updateServiceTypeSelect();
      renderCustomServiceTypes();
      renderDashboard();
      renderRecords();
      renderAlerts();
      updateAppInfo();
      updateTabBadges();
      
      // تنظیم تاریخ‌های پیش‌فرض
      const today = new Date().toISOString().split('T')[0];
      document.getElementById('serviceDate').value = today;
      
      const nextDate = new Date();
      nextDate.setMonth(nextDate.getMonth() + 6);
      document.getElementById('nextDate').value = nextDate.toISOString().split('T')[0];
      
      const lastYear = new Date();
      lastYear.setFullYear(lastYear.getFullYear() - 1);
      document.getElementById('reportFrom').value = lastYear.toISOString().split('T')[0];
      document.getElementById('reportTo').value = today;
      
      // تنظیم کارکرد فعلی خودرو
      const currentCar = getCurrentCar();
      if (currentCar) {
        document.getElementById('odometer').value = currentCar.odometer || 0;
      }
      
      if (window.matchMedia('(display-mode: standalone)').matches) {
        document.getElementById('pwaStatus').textContent = 'نصب شده';
      }
      
      // افزودن افکت ripple به دکمه‌ها
      addRippleEffects();
      
      console.log('مقداردهی اولیه برنامه تکمیل شد');
    }
    
    // توابع کنترل هدر
    function initHeader() {
      // رویداد اسکرول
      window.addEventListener('scroll', handleScroll);
      
      // رویداد رسیز
      window.addEventListener('resize', handleResize);
      
      // حالت موبایل
      if (window.innerWidth <= 768) {
        setTimeout(() => {
          collapseHeader();
        }, 2000);
      }
    }
    
    function handleScroll() {
      const scrollTop = window.pageYOffset || document.documentElement.scrollTop;
      const scrollDelta = scrollTop - lastScrollTop;
      
      // اگر اسکرول به پایین و بیشتر از 50 پیکسل
      if (scrollDelta > 5 && scrollTop > 100 && headerState === 'expanded') {
        collapseHeader();
      }
      // اگر اسکرول به بالا و نزدیک به بالای صفحه
      else if (scrollDelta < -5 && scrollTop < 50 && headerState === 'collapsed') {
        expandHeader();
      }
      
      lastScrollTop = scrollTop;
    }
    
    function handleResize() {
      // هیچ کاری لازم نیست
    }
    
    function toggleHeader() {
      if (headerState === 'collapsed' || headerState === 'hidden') {
        expandHeader();
      } else {
        collapseHeader();
      }
    }
    
    function expandHeader() {
      clearTimeout(autoHideTimeout);
      
      header.classList.remove('collapsed', 'hidden');
      headerState = 'expanded';
      
      // انیمیشن هامبورگر
      if (hamburgerBtn) {
        hamburgerBtn.innerHTML = '<i class="fas fa-times"></i>';
        hamburgerBtn.style.animation = 'none';
        setTimeout(() => {
          hamburgerBtn.style.animation = 'pulse 2s infinite';
        }, 10);
      }
    }
    
    function collapseHeader() {
      header.classList.add('collapsed');
      header.classList.remove('hidden');
      headerState = 'collapsed';
      
      // انیمیشن هامبورگر
      if (hamburgerBtn) {
        hamburgerBtn.innerHTML = '<i class="fas fa-bars"></i>';
      }
      
      // مخفی کردن خودکار بعد از 5 ثانیه
      autoHideTimeout = setTimeout(() => {
        if (headerState === 'collapsed') {
          header.classList.add('hidden');
          headerState = 'hidden';
        }
      }, 5000);
    }
    
    function addRippleEffects() {
      const buttons = document.querySelectorAll('.header-btn, .add-car-btn, .btn');
      buttons.forEach(btn => {
        btn.addEventListener('click', function(e) {
          // ایجاد افکت موج
          const rect = btn.getBoundingClientRect();
          const x = e.clientX - rect.left;
          const y = e.clientY - rect.top;
          
          const ripple = document.createElement('span');
          ripple.style.left = x + 'px';
          ripple.style.top = y + 'px';
          ripple.classList.add('ripple');
          
          this.appendChild(ripple);
          
          setTimeout(() => {
            ripple.remove();
          }, 600);
        });
      });
    }
    
    // توابع مدیریت خودروها
    function loadCars() {
      console.log('بارگذاری خودروها از localStorage:', cars);
      const carSelect = document.getElementById('carSelect');
      carSelect.innerHTML = '';
      
      if (cars.length === 0) {
        console.log('هیچ خودرویی یافت نشد');
        const option = document.createElement('option');
        option.value = '';
        option.textContent = '-- خودرویی وجود ندارد --';
        carSelect.appendChild(option);
      } else {
        cars.forEach(car => {
          const option = document.createElement('option');
          option.value = car.id;
          option.textContent = `${car.name} - ${car.plate}`;
          if (car.id === currentCarId) {
            option.selected = true;
          }
          carSelect.appendChild(option);
        });
      }
      
      updateCurrentCarDisplay();
      renderCarsList();
    }
    
    function getCurrentCar() {
      return cars.find(car => car.id === currentCarId);
    }
    
    function changeCar() {
      const carSelect = document.getElementById('carSelect');
      const selectedId = carSelect.value;
      
      console.log('تغییر خودرو از', currentCarId, 'به', selectedId);
      
      if (!selectedId || selectedId === '') {
        showNotification('لطفا یک خودرو انتخاب کنید', 'warning');
        return;
      }
      
      currentCarId = selectedId;
      localStorage.setItem('currentCarId', currentCarId);
      
      updateCurrentCarDisplay();
      renderDashboard();
      renderRecords();
      renderAlerts();
      updateAppInfo();
      
      // بروزرسانی کارکرد در فرم
      const currentCar = getCurrentCar();
      if (currentCar) {
        document.getElementById('odometer').value = currentCar.odometer || 0;
      }
      
      showNotification('🚗 خودرو تغییر کرد', 'info');
    }
    
    function updateCurrentCarDisplay() {
      const currentCar = getCurrentCar();
      if (currentCar) {
        document.getElementById('appTitle').textContent = currentCar.name;
        let subtitle = currentCar.plate;
        if (currentCar.model) {
          subtitle += ` - ${currentCar.model}`;
        }
        subtitle += ` - کارکرد: ${(currentCar.odometer || 0).toLocaleString()} کیلومتر`;
        document.getElementById('appSubtitle').textContent = subtitle;
      }
    }
    
    function showAddCarModal() {
      // پاک کردن فرم
      document.getElementById('carNameInput').value = '';
      document.getElementById('carPlateInput').value = '';
      document.getElementById('carOdometerInput').value = '0';
      document.getElementById('carModelInput').value = '';
      
      // تنظیم حالت افزودن
      const modal = document.getElementById('addCarModal');
      const header = modal.querySelector('.modal-header h3');
      const submitBtn = modal.querySelector('.btn-success');
      
      header.innerHTML = '<i class="fas fa-plus-circle"></i> افزودن خودرو جدید';
      submitBtn.innerHTML = '<i class="fas fa-check"></i> افزودن خودرو';
      submitBtn.onclick = addCar;
      
      modal.style.display = 'flex';
      console.log('نمایش مودال افزودن خودرو');
    }
    
    function closeAddCarModal() {
      document.getElementById('addCarModal').style.display = 'none';
    }
    
    function addCar() {
      const name = document.getElementById('carNameInput').value.trim();
      const plate = document.getElementById('carPlateInput').value.trim();
      const odometer = parseInt(document.getElementById('carOdometerInput').value) || 0;
      const model = document.getElementById('carModelInput').value.trim();
      
      console.log('اطلاعات وارد شده:', { name, plate, odometer, model });
      
      // اعتبارسنجی
      if (!name || name === '') {
        showNotification('لطفا نام خودرو را وارد کنید', 'warning');
        document.getElementById('carNameInput').focus();
        return;
      }
      
      if (!plate || plate === '') {
        showNotification('لطفا شماره پلاک را وارد کنید', 'warning');
        document.getElementById('carPlateInput').focus();
        return;
      }
      
      // بررسی تکراری نبودن پلاک
      const isDuplicate = cars.some(car => car.plate === plate);
      if (isDuplicate) {
        showNotification('این شماره پلاک قبلاً ثبت شده است', 'warning');
        document.getElementById('carPlateInput').focus();
        return;
      }
      
      // ایجاد خودروی جدید
      const newCar = {
        id: Date.now().toString(),
        name,
        plate,
        model: model || null,
        odometer,
        createdAt: new Date().toISOString()
      };
      
      console.log('خودروی جدید:', newCar);
      
      // ذخیره در آرایه و localStorage
      cars.push(newCar);
      localStorage.setItem('cars', JSON.stringify(cars));
      
      // انتخاب خودروی جدید
      currentCarId = newCar.id;
      localStorage.setItem('currentCarId', currentCarId);
      
      // بستن مودال و بروزرسانی نمایش
      closeAddCarModal();
      loadCars();
      renderDashboard();
      updateAppInfo();
      
      console.log('خودرو با موفقیت اضافه شد. کل خودروها:', cars);
      showNotification(`✅ خودرو "${name}" با موفقیت اضافه شد`, 'success');
    }
    
    function renderCarsList() {
      const carsListDiv = document.getElementById('carsList');
      if (!carsListDiv) return;
      
      console.log('رندر لیست خودروها، تعداد:', cars.length);
      
      carsListDiv.innerHTML = '';
      
      if (cars.length === 0) {
        carsListDiv.innerHTML = `
          <div class="empty-state" style="grid-column: 1/-1;">
            <div class="empty-icon">
              <i class="fas fa-car"></i>
            </div>
            <h3>🚗 هیچ خودرویی ثبت نشده است</h3>
            <p>برای شروع، اولین خودروی خود را اضافه کنید.</p>
            <button class="btn btn-primary" onclick="showAddCarModal()" style="margin-top: var(--spacing-md);">
              <i class="fas fa-plus"></i> افزودن خودرو
            </button>
          </div>
        `;
        return;
      }
      
      cars.forEach(car => {
        const isActive = car.id === currentCarId;
        const carRecords = maintenanceRecords.filter(record => record.carId === car.id);
        const totalCost = carRecords.reduce((sum, record) => sum + (parseInt(record.cost) || 0), 0);
        
        const carCard = document.createElement('div');
        carCard.className = `car-card ${isActive ? 'active' : ''}`;
        carCard.innerHTML = `
          <div class="car-card-header">
            <div class="car-card-icon">
              <i class="fas fa-car"></i>
            </div>
            <div>
              <div class="car-card-title">${car.name}</div>
              <div class="car-card-subtitle">${car.plate}</div>
              ${car.model ? `<div class="car-card-subtitle">${car.model}</div>` : ''}
            </div>
          </div>
          
          <div class="car-card-stats">
            <div class="car-stat">
              <div class="car-stat-value">${carRecords.length}</div>
              <div class="car-stat-label">سوابق</div>
            </div>
            <div class="car-stat">
              <div class="car-stat-value">${totalCost.toLocaleString()}</div>
              <div class="car-stat-label">هزینه</div>
            </div>
          </div>
          
          <div class="car-card-actions">
            <button class="car-action-btn select" onclick="selectCar('${car.id}')" ${isActive ? 'disabled' : ''}>
              <i class="fas fa-check"></i> ${isActive ? 'انتخاب شده' : 'انتخاب'}
            </button>
            <button class="car-action-btn edit" onclick="editCar('${car.id}')">
              <i class="fas fa-edit"></i>
            </button>
            <button class="car-action-btn delete" onclick="deleteCar('${car.id}')" ${cars.length <= 1 ? 'disabled' : ''}>
              <i class="fas fa-trash"></i>
            </button>
          </div>
        `;
        
        carsListDiv.appendChild(carCard);
      });
    }
    
    function selectCar(carId) {
      console.log('انتخاب خودرو:', carId);
      currentCarId = carId;
      localStorage.setItem('currentCarId', currentCarId);
      
      loadCars();
      renderDashboard();
      renderRecords();
      renderAlerts();
      updateAppInfo();
      
      showNotification('🚗 خودرو تغییر کرد', 'info');
    }
    
    function editCar(carId) {
      const car = cars.find(c => c.id === carId);
      if (!car) {
        console.log('خودرو یافت نشد:', carId);
        return;
      }
      
      console.log('ویرایش خودرو:', car);
      
      // پر کردن فرم با اطلاعات خودرو
      document.getElementById('carNameInput').value = car.name;
      document.getElementById('carPlateInput').value = car.plate;
      document.getElementById('carOdometerInput').value = car.odometer || 0;
      document.getElementById('carModelInput').value = car.model || '';
      
      // تغییر مودال به حالت ویرایش
      const modal = document.getElementById('addCarModal');
      const header = modal.querySelector('.modal-header h3');
      const submitBtn = modal.querySelector('.btn-success');
      
      header.innerHTML = '<i class="fas fa-edit"></i> ویرایش خودرو';
      submitBtn.innerHTML = '<i class="fas fa-save"></i> ذخیره تغییرات';
      submitBtn.onclick = function() { updateCar(carId); };
      
      modal.style.display = 'flex';
    }
    
    function updateCar(carId) {
      const carIndex = cars.findIndex(c => c.id === carId);
      if (carIndex === -1) {
        showNotification('خودرو یافت نشد', 'danger');
        return;
      }
      
      const name = document.getElementById('carNameInput').value.trim();
      const plate = document.getElementById('carPlateInput').value.trim();
      const odometer = parseInt(document.getElementById('carOdometerInput').value) || 0;
      const model = document.getElementById('carModelInput').value.trim();
      
      console.log('به‌روزرسانی خودرو:', { name, plate, odometer, model });
      
      // اعتبارسنجی
      if (!name || name === '') {
        showNotification('لطفا نام خودرو را وارد کنید', 'warning');
        return;
      }
      
      if (!plate || plate === '') {
        showNotification('لطفا شماره پلاک را وارد کنید', 'warning');
        return;
      }
      
      // بررسی تکراری نبودن پلاک (به جز خود جاری)
      const isDuplicate = cars.some(car => car.plate === plate && car.id !== carId);
      if (isDuplicate) {
        showNotification('این شماره پلاک قبلاً ثبت شده است', 'warning');
        return;
      }
      
      // به‌روزرسانی اطلاعات خودرو
      cars[carIndex] = {
        ...cars[carIndex],
        name,
        plate,
        model: model || null,
        odometer
      };
      
      localStorage.setItem('cars', JSON.stringify(cars));
      
      closeAddCarModal();
      loadCars();
      renderDashboard();
      updateAppInfo();
      
      console.log('خودرو با موفقیت به‌روزرسانی شد');
      showNotification(`✅ خودرو "${name}" ویرایش شد`, 'success');
    }
    
    function deleteCar(carId) {
      if (cars.length <= 1) {
        showNotification('حداقل یک خودرو باید وجود داشته باشد', 'warning');
        return;
      }
      
      if (!confirm('آیا از حذف این خودرو مطمئن هستید؟ تمام سوابق مربوطه نیز حذف خواهند شد.')) {
        return;
      }
      
      const car = cars.find(c => c.id === carId);
      if (!car) return;
      
      // حذف خودرو
      cars = cars.filter(c => c.id !== carId);
      
      // حذف سوابق مربوط به این خودرو
      maintenanceRecords = maintenanceRecords.filter(record => record.carId !== carId);
      
      // اگر خودروی جاری حذف شده، اولین خودرو را انتخاب کن
      if (currentCarId === carId) {
        currentCarId = cars.length > 0 ? cars[0].id : null;
        localStorage.setItem('currentCarId', currentCarId);
      }
      
      localStorage.setItem('cars', JSON.stringify(cars));
      localStorage.setItem('maintenanceRecords', JSON.stringify(maintenanceRecords));
      
      loadCars();
      renderDashboard();
      renderRecords();
      renderAlerts();
      updateAppInfo();
      
      showNotification(`✅ خودرو "${car.name}" حذف شد`, 'success');
    }
    
    // توابع مدیریت انواع سفارشی
    function toggleCustomTypeField() {
      const serviceType = document.getElementById('serviceType').value;
      document.getElementById('customTypeContainer').style.display = 
        serviceType === 'سایر' ? 'block' : 'none';
    }
    
    function addCustomServiceType() {
      const input = document.getElementById('customServiceType');
      const type = input.value.trim();
      
      if (!type) {
        showNotification('لطفا نام نوع سرویس را وارد کنید', 'warning');
        return;
      }
      
      if (customServiceTypes.includes(type)) {
        showNotification('این نوع سرویس قبلاً اضافه شده است', 'warning');
        return;
      }
      
      customServiceTypes.push(type);
      localStorage.setItem('customServiceTypes', JSON.stringify(customServiceTypes));
      
      input.value = '';
      updateServiceTypeSelect();
      renderCustomServiceTypes();
      
      document.getElementById('serviceType').value = type;
      document.getElementById('customTypeContainer').style.display = 'none';
      
      showNotification(`✅ نوع سرویس "${type}" اضافه شد`, 'success');
    }
    
    function addNewCustomType() {
      const input = document.getElementById('newCustomType');
      const type = input.value.trim();
      
      if (!type) {
        showNotification('لطفا نام نوع سرویس را وارد کنید', 'warning');
        return;
      }
      
      if (customServiceTypes.includes(type)) {
        showNotification('این نوع سرویس قبلاً اضافه شده است', 'warning');
        return;
      }
      
      customServiceTypes.push(type);
      localStorage.setItem('customServiceTypes', JSON.stringify(customServiceTypes));
      
      input.value = '';
      updateServiceTypeSelect();
      renderCustomServiceTypes();
      
      showNotification(`✅ نوع سرویس "${type}" اضافه شد`, 'success');
    }
    
    function removeCustomServiceType(type) {
      if (!confirm(`آیا از حذف نوع سرویس "${type}" مطمئن هستید؟`)) return;
      
      customServiceTypes = customServiceTypes.filter(t => t !== type);
      localStorage.setItem('customServiceTypes', JSON.stringify(customServiceTypes));
      
      updateServiceTypeSelect();
      renderCustomServiceTypes();
      
      showNotification('✅ نوع سرویس حذف شد', 'success');
    }
    
    function updateServiceTypeSelect() {
      const select = document.getElementById('serviceType');
      select.innerHTML = `
        <option value="">-- انتخاب کنید --</option>
        <option value="روغن موتور">🛢️ روغن موتور</option>
        <option value="لاستیک">🚗 لاستیک</option>
        <option value="ترمز">🛑 ترمز</option>
        <option value="تسمه تایم">⚙️ تسمه تایم</option>
        <option value="فیلترها">🌫️ فیلترها</option>
        <option value="بیمه">📄 بیمه</option>
        <option value="معاینه فنی">🔧 معاینه فنی</option>
        <option value="تعمیرات اساسی">🔨 تعمیرات اساسی</option>
        <option value="سایر">➕ سایر (تعریف جدید)</option>
      `;
      
      customServiceTypes.forEach(type => {
        const option = document.createElement('option');
        option.value = type;
        option.textContent = `🔧 ${type}`;
        select.appendChild(option);
      });
    }
    
    function renderCustomServiceTypes() {
      const container = document.getElementById('customTypesList');
      if (!container) return;
      
      container.innerHTML = '';
      
      if (customServiceTypes.length === 0) {
        container.innerHTML = '<p style="color: #999; text-align: center; padding: var(--spacing-md);">هنوز نوع سفارشی اضافه نکرده‌اید</p>';
        return;
      }
      
      customServiceTypes.forEach(type => {
        const tag = document.createElement('div');
        tag.className = 'type-tag';
        tag.innerHTML = `
          <div class="type-tag-text">
            <i class="fas fa-wrench"></i>
            <span>${type}</span>
          </div>
          <div class="type-tag-remove" onclick="removeCustomServiceType('${type}')" title="حذف">
            <i class="fas fa-times"></i>
          </div>
        `;
        container.appendChild(tag);
      });
    }
    
    // توابع اصلی برنامه
    function addMaintenanceRecord() {
      const currentCar = getCurrentCar();
      if (!currentCar) {
        showNotification('لطفا ابتدا یک خودرو انتخاب کنید', 'warning');
        return;
      }
      
      const serviceType = document.getElementById('serviceType').value;
      const itemName = document.getElementById('itemName').value.trim();
      const serviceDate = document.getElementById('serviceDate').value;
      const odometer = parseInt(document.getElementById('odometer').value) || 0;
      const cost = parseInt(document.getElementById('cost').value) || 0;
      const repeatType = document.getElementById('repeatType').value;
      const repeatKm = parseInt(document.getElementById('repeatKm').value) || 0;
      const repeatMonth = parseInt(document.getElementById('repeatMonth').value) || 0;
      const nextDate = document.getElementById('nextDate').value;
      const description = document.getElementById('description').value.trim();
      
      if (!serviceType || !itemName || !serviceDate) {
        showNotification('لطفا فیلدهای ضروری را پر کنید', 'danger');
        return;
      }
      
      // بروزرسانی کارکرد خودرو
      if (odometer > currentCar.odometer) {
        const carIndex = cars.findIndex(c => c.id === currentCarId);
        if (carIndex !== -1) {
          cars[carIndex].odometer = odometer;
          localStorage.setItem('cars', JSON.stringify(cars));
          updateCurrentCarDisplay();
        }
      }
      
      const record = {
        id: Date.now().toString(),
        carId: currentCarId,
        serviceType,
        itemName,
        serviceDate,
        odometer,
        cost,
        repeatType,
        repeatKm: repeatType === 'km' || repeatType === 'both' ? repeatKm : null,
        repeatMonth: repeatType === 'time' || repeatType === 'both' ? repeatMonth : null,
        nextDate: repeatType !== 'none' ? nextDate : null,
        description,
        status: 'completed',
        createdAt: new Date().toISOString()
      };
      
      maintenanceRecords.push(record);
      localStorage.setItem('maintenanceRecords', JSON.stringify(maintenanceRecords));
      
      clearForm();
      renderDashboard();
      renderRecords();
      renderAlerts();
      updateAppInfo();
      updateTabBadges();
      checkAlerts();
      
      showNotification('✅ سرویس با موفقیت ثبت شد', 'success');
    }
    
    function toggleRepeatFields() {
      const repeatType = document.getElementById('repeatType').value;
      const repeatFields = document.getElementById('repeatFields');
      const nextDateContainer = document.getElementById('nextDateContainer');
      const repeatKmContainer = document.getElementById('repeatKmContainer');
      const repeatMonthContainer = document.getElementById('repeatMonthContainer');
      
      if (repeatType === 'none') {
        repeatFields.style.display = 'none';
        nextDateContainer.style.display = 'none';
      } else {
        repeatFields.style.display = 'grid';
        nextDateContainer.style.display = 'block';
        
        repeatKmContainer.style.display = repeatType === 'km' || repeatType === 'both' ? 'block' : 'none';
        repeatMonthContainer.style.display = repeatType === 'time' || repeatType === 'both' ? 'block' : 'none';
        
        // محاسبه تاریخ بعدی
        if (repeatType === 'time' || repeatType === 'both') {
          const serviceDate = document.getElementById('serviceDate').value;
          if (serviceDate) {
            const nextDate = new Date(serviceDate);
            const repeatMonth = parseInt(document.getElementById('repeatMonth').value) || 0;
            nextDate.setMonth(nextDate.getMonth() + repeatMonth);
            document.getElementById('nextDate').value = nextDate.toISOString().split('T')[0];
          }
        }
      }
    }
    
    function quickAdd(type) {
      document.getElementById('serviceType').value = type;
      
      const currentCar = getCurrentCar();
      const today = new Date();
      const nextDate = new Date();
      
      if (type === 'روغن موتور') {
        document.getElementById('itemName').value = 'روغن موتور 10W40';
        document.getElementById('cost').value = '150000';
        document.getElementById('repeatType').value = 'both';
        document.getElementById('repeatKm').value = '10000';
        document.getElementById('repeatMonth').value = '6';
        nextDate.setMonth(nextDate.getMonth() + 6);
      } else if (type === 'لاستیک') {
        document.getElementById('itemName').value = 'لاستیک رادیال';
        document.getElementById('cost').value = '800000';
        document.getElementById('repeatType').value = 'both';
        document.getElementById('repeatKm').value = '50000';
        document.getElementById('repeatMonth').value = '36';
        nextDate.setMonth(nextDate.getMonth() + 36);
      } else if (type === 'بیمه') {
        document.getElementById('itemName').value = 'بیمه شخص ثالث';
        document.getElementById('cost').value = '2500000';
        document.getElementById('repeatType').value = 'time';
        document.getElementById('repeatMonth').value = '12';
        nextDate.setMonth(nextDate.getMonth() + 12);
      }
      
      document.getElementById('odometer').value = currentCar ? currentCar.odometer || 0 : 0;
      document.getElementById('nextDate').value = nextDate.toISOString().split('T')[0];
      toggleRepeatFields();
    }
    
    function clearForm() {
      document.getElementById('serviceType').value = '';
      document.getElementById('itemName').value = '';
      document.getElementById('cost').value = '';
      document.getElementById('repeatType').value = 'none';
      document.getElementById('repeatKm').value = '';
      document.getElementById('repeatMonth').value = '';
      document.getElementById('description').value = '';
      document.getElementById('customTypeContainer').style.display = 'none';
      document.getElementById('customServiceType').value = '';
      
      const currentCar = getCurrentCar();
      document.getElementById('odometer').value = currentCar ? currentCar.odometer || 0 : 0;
      
      toggleRepeatFields();
    }
    
    function renderDashboard() {
      const currentCar = getCurrentCar();
      if (!currentCar) {
        document.getElementById('totalCost').textContent = '0';
        document.getElementById('pendingCount').textContent = '0';
        document.getElementById('alertCount').textContent = '0';
        document.getElementById('lastOdo').textContent = '0';
        return;
      }
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      
      // محاسبه مجموع هزینه‌ها
      const totalCost = carRecords.reduce((sum, record) => sum + (parseInt(record.cost) || 0), 0);
      document.getElementById('totalCost').textContent = totalCost.toLocaleString();
      
      // محاسبه تعمیرات عقب‌افتاده
      const today = new Date();
      const pendingCount = carRecords.filter(record => {
        if (!record.nextDate) return false;
        const nextDate = new Date(record.nextDate);
        return nextDate < today;
      }).length;
      
      document.getElementById('pendingCount').textContent = pendingCount;
      
      // محاسبه هشدارهای فعال (۳۰ روز آینده)
      const alertCount = carRecords.filter(record => {
        if (!record.nextDate) return false;
        const nextDate = new Date(record.nextDate);
        const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
        return daysUntil <= 30 && daysUntil > 0;
      }).length;
      
      document.getElementById('alertCount').textContent = alertCount;
      
      // آخرین کارکرد
      const lastRecord = [...carRecords].sort((a, b) => b.odometer - a.odometer)[0];
      const lastOdo = lastRecord ? lastRecord.odometer : (currentCar.odometer || 0);
      document.getElementById('lastOdo').textContent = lastOdo.toLocaleString();
      
      // هشدارهای فوری
      renderUrgentAlerts();
    }
    
    function renderUrgentAlerts() {
      const urgentAlertsDiv = document.getElementById('urgentAlerts');
      const urgentAlertsList = document.getElementById('urgentAlertsList');
      urgentAlertsList.innerHTML = '';
      
      const currentCar = getCurrentCar();
      if (!currentCar) {
        urgentAlertsDiv.style.display = 'none';
        return;
      }
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      const today = new Date();
      
      const urgentRecords = carRecords.filter(record => {
        if (!record.nextDate) return false;
        const nextDate = new Date(record.nextDate);
        const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
        return daysUntil <= 7;
      });
      
      document.getElementById('urgentAlertsCount').textContent = urgentRecords.length;
      
      if (urgentRecords.length === 0) {
        urgentAlertsDiv.style.display = 'none';
        return;
      } else {
        urgentAlertsDiv.style.display = 'block';
      }
      
      urgentRecords.forEach(record => {
        const nextDate = new Date(record.nextDate);
        const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
        
        const alertClass = daysUntil <= 0 ? 'danger' : 
                          (daysUntil <= 3 ? 'warning' : 'info');
        const icon = daysUntil <= 0 ? 'fa-exclamation-circle' : 
                    (daysUntil <= 3 ? 'fa-exclamation-triangle' : 'fa-clock');
        
        const alertCard = document.createElement('div');
        alertCard.className = `alert-card ${alertClass}`;
        alertCard.innerHTML = `
          <div class="alert-card-header">
            <i class="fas ${icon}"></i>
            <div>
              <div class="alert-card-title">${record.serviceType}</div>
              <div class="alert-card-desc">${record.itemName}</div>
            </div>
          </div>
          <div class="alert-card-desc">
            <div>📅 تاریخ نوبت: ${record.nextDate}</div>
            <div>🛣️ کارکرد پیشنهادی: ${(record.odometer + (record.repeatKm || 0)).toLocaleString()} کیلومتر</div>
            <div class="alert-time time-${alertClass}">
              ${daysUntil <= 0 ? '🚨 موعد گذشته!' : `${daysUntil} روز باقی مانده`}
            </div>
          </div>
        `;
        
        urgentAlertsList.appendChild(alertCard);
      });
    }
    
    function renderRecords(filter = currentFilter) {
      currentFilter = filter;
      
      document.querySelectorAll('.filter-btn').forEach(btn => {
        btn.classList.remove('active');
        if (btn.textContent.includes('همه') && filter === 'all') {
          btn.classList.add('active');
        } else if (btn.textContent.includes(filter)) {
          btn.classList.add('active');
        }
      });
      
      const tbody = document.getElementById('recordsBody');
      const emptyState = document.getElementById('emptyRecords');
      const recordsCount = document.getElementById('recordsCount');
      
      tbody.innerHTML = '';
      
      const currentCar = getCurrentCar();
      if (!currentCar) {
        emptyState.style.display = 'block';
        recordsCount.textContent = '0 رکورد';
        return;
      }
      
      let filteredRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      if (filter !== 'all') {
        filteredRecords = filteredRecords.filter(record => record.serviceType === filter);
      }
      
      recordsCount.textContent = `${filteredRecords.length} رکورد`;
      
      if (filteredRecords.length === 0) {
        emptyState.style.display = 'block';
        return;
      } else {
        emptyState.style.display = 'none';
      }
      
      filteredRecords.sort((a, b) => new Date(b.serviceDate) - new Date(a.serviceDate));
      
      filteredRecords.forEach(record => {
        const row = document.createElement('tr');
        
        let statusBadge = '<span class="badge badge-success">✅ انجام شده</span>';
        if (record.nextDate) {
          const today = new Date();
          const nextDate = new Date(record.nextDate);
          const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
          
          if (daysUntil <= 0) {
            statusBadge = '<span class="badge badge-danger">🚨 عقب افتاده</span>';
          } else if (daysUntil <= 30) {
            statusBadge = '<span class="badge badge-warning">⏰ نزدیک موعد</span>';
          } else {
            statusBadge = '<span class="badge badge-info">📅 آینده</span>';
          }
        }
        
        row.innerHTML = `
          <td>
            <div style="font-weight: 600;">${record.serviceType}</div>
            ${record.description ? `<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">${record.description.substring(0, 30)}${record.description.length > 30 ? '...' : ''}</div>` : ''}
          </td>
          <td>${record.itemName}</td>
          <td>${record.serviceDate}</td>
          <td>${record.odometer.toLocaleString()}</td>
          <td><strong>${record.cost.toLocaleString()}</strong></td>
          <td>${statusBadge}</td>
          <td>
            <div style="display: flex; gap: 8px;">
              <button class="btn btn-secondary" style="padding: 6px 12px;" onclick="viewRecord('${record.id}')" title="مشاهده">
                <i class="fas fa-eye"></i>
              </button>
              <button class="btn btn-danger" style="padding: 6px 12px;" onclick="deleteRecord('${record.id}')" title="حذف">
                <i class="fas fa-trash"></i>
              </button>
            </div>
          </td>
        `;
        
        tbody.appendChild(row);
      });
    }
    
    function viewRecord(id) {
      const record = maintenanceRecords.find(r => r.id === id);
      if (!record) return;
      
      const today = new Date();
      const nextDate = record.nextDate ? new Date(record.nextDate) : null;
      const daysUntil = nextDate ? Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24)) : null;
      
      let statusInfo = '';
      if (nextDate) {
        if (daysUntil <= 0) {
          statusInfo = `<p><strong>🚨 وضعیت:</strong> <span style="color: #f44336;">موعد گذشته (${Math.abs(daysUntil)} روز)</span></p>`;
        } else if (daysUntil <= 30) {
          statusInfo = `<p><strong>⏰ وضعیت:</strong> <span style="color: #ff9800;">نزدیک موعد (${daysUntil} روز باقی مانده)</span></p>`;
        } else {
          statusInfo = `<p><strong>✅ وضعیت:</strong> <span style="color: #4caf50;">در موعد مقرر (${daysUntil} روز باقی مانده)</span></p>`;
        }
      }
      
      let repeatInfo = '';
      if (record.repeatType !== 'none') {
        repeatInfo = `
          <p><strong>🔄 نوع تکرار:</strong> ${getRepeatTypeText(record.repeatType)}</p>
          ${record.repeatKm ? `<p><strong>📏 تکرار بعد از:</strong> ${record.repeatKm.toLocaleString()} کیلومتر</p>` : ''}
          ${record.repeatMonth ? `<p><strong>🗓️ تکرار بعد از:</strong> ${record.repeatMonth} ماه</p>` : ''}
          ${record.nextDate ? `<p><strong>⏰ تاریخ نوبت بعدی:</strong> ${record.nextDate}</p>` : ''}
        `;
      }
      
      const car = cars.find(c => c.id === record.carId);
      const carInfo = car ? `<p><strong>🚗 خودرو:</strong> ${car.name} - ${car.plate}</p>` : '';
      
      document.getElementById('modalBody').innerHTML = `
        ${carInfo}
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 20px;">
          <div>
            <p><strong>📋 نوع سرویس:</strong></p>
            <p><strong>🔧 قطعه/خدمت:</strong></p>
            <p><strong>📅 تاریخ انجام:</strong></p>
            <p><strong>🛣️ کارکرد خودرو:</strong></p>
            <p><strong>💰 هزینه:</strong></p>
          </div>
          <div>
            <p>${record.serviceType}</p>
            <p>${record.itemName}</p>
            <p>${record.serviceDate}</p>
            <p>${record.odometer.toLocaleString()} کیلومتر</p>
            <p>${record.cost.toLocaleString()} تومان</p>
          </div>
        </div>
        
        ${repeatInfo}
        ${statusInfo}
        
        ${record.description ? `
          <p><strong>📝 توضیحات:</strong></p>
          <div style="background: #f8f9fa; padding: 12px; border-radius: 8px; margin-top: 8px;">
            ${record.description}
          </div>
        ` : ''}
        
        <p style="margin-top: 20px; color: #666; font-size: 0.9rem;">
          <strong>📅 تاریخ ثبت:</strong> ${new Date(record.createdAt).toLocaleDateString('fa-IR')}
        </p>
      `;
      
      document.getElementById('infoModal').style.display = 'flex';
    }
    
    function deleteRecord(id) {
      if (confirm('آیا از حذف این رکورد مطمئن هستید؟')) {
        maintenanceRecords = maintenanceRecords.filter(record => record.id !== id);
        localStorage.setItem('maintenanceRecords', JSON.stringify(maintenanceRecords));
        
        renderDashboard();
        renderRecords();
        renderAlerts();
        updateAppInfo();
        updateTabBadges();
        
        showNotification('✅ رکورد حذف شد', 'success');
      }
    }
    
    function renderAlerts() {
      const alertsListDiv = document.getElementById('alertsList');
      const emptyAlerts = document.getElementById('emptyAlerts');
      const totalAlertsCount = document.getElementById('totalAlertsCount');
      
      alertsListDiv.innerHTML = '';
      
      const currentCar = getCurrentCar();
      if (!currentCar) {
        emptyAlerts.style.display = 'block';
        totalAlertsCount.textContent = '0';
        return;
      }
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      const today = new Date();
      
      const upcomingRecords = carRecords
        .filter(record => record.nextDate)
        .map(record => {
          const nextDate = new Date(record.nextDate);
          const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
          return { ...record, daysUntil };
        })
        .sort((a, b) => a.daysUntil - b.daysUntil);
      
      totalAlertsCount.textContent = upcomingRecords.length;
      
      if (upcomingRecords.length === 0) {
        emptyAlerts.style.display = 'block';
        return;
      } else {
        emptyAlerts.style.display = 'none';
      }
      
      upcomingRecords.forEach(record => {
        const alertClass = record.daysUntil <= 0 ? 'danger' : 
                          (record.daysUntil <= 7 ? 'warning' : 'info');
        const icon = record.daysUntil <= 0 ? 'fa-exclamation-circle' : 
                    (record.daysUntil <= 7 ? 'fa-exclamation-triangle' : 'fa-clock');
        
        const alertCard = document.createElement('div');
        alertCard.className = `alert-card ${alertClass}`;
        alertCard.innerHTML = `
          <div class="alert-card-header">
            <i class="fas ${icon}"></i>
            <div>
              <div class="alert-card-title">${record.serviceType}</div>
              <div class="alert-card-desc">${record.itemName}</div>
            </div>
          </div>
          <div class="alert-card-desc">
            <div>📅 آخرین سرویس: ${record.serviceDate}</div>
            <div>🛣️ کارکرد: ${record.odometer.toLocaleString()} کیلومتر</div>
            <div>📅 تاریخ نوبت: ${record.nextDate}</div>
            ${record.repeatKm ? `<div>🔄 تکرار بعد از: ${record.repeatKm.toLocaleString()} کیلومتر</div>` : ''}
            <div class="alert-time time-${alertClass}">
              ${record.daysUntil <= 0 ? '🚨 موعد گذشته!' : `${record.daysUntil} روز باقی مانده`}
            </div>
          </div>
        `;
        
        alertsListDiv.appendChild(alertCard);
      });
    }
    
    function checkAlerts() {
      const currentCar = getCurrentCar();
      if (!currentCar) return;
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      const today = new Date();
      
      const urgentAlerts = carRecords.filter(record => {
        if (!record.nextDate) return false;
        const nextDate = new Date(record.nextDate);
        const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
        return daysUntil <= 7;
      });
      
      if (urgentAlerts.length > 0 && !document.hidden) {
        showNotification(`🔔 ${urgentAlerts.length} سرویس نزدیک موعد دارید`, 'warning');
      }
    }
    
    function getRepeatTypeText(type) {
      switch(type) {
        case 'none': return '⏹️ بدون تکرار';
        case 'km': return '🛣️ بر اساس کارکرد';
        case 'time': return '📅 بر اساس زمان';
        case 'both': return '🔄 کارکرد و زمان';
        default: return 'نامشخص';
      }
    }
    
    function filterRecords(filter) {
      renderRecords(filter);
    }
    
    function switchTab(tabName) {
      document.querySelectorAll('.tab-content').forEach(tab => {
        tab.classList.remove('active');
      });
      
      document.querySelectorAll('.tab').forEach(tab => {
        tab.classList.remove('active');
      });
      
      document.getElementById(tabName).classList.add('active');
      document.querySelector(`.tab[onclick="switchTab('${tabName}')"]`).classList.add('active');
      
      if (tabName === 'alerts') {
        renderAlerts();
      } else if (tabName === 'cars') {
        renderCarsList();
      } else if (tabName === 'settings') {
        updateAppInfo();
      }
    }
    
    function updateTabBadges() {
      const currentCar = getCurrentCar();
      if (!currentCar) {
        document.getElementById('recordsBadge').textContent = '0';
        document.getElementById('alertsBadge').textContent = '0';
        return;
      }
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      const today = new Date();
      
      const upcomingCount = carRecords.filter(record => {
        if (!record.nextDate) return false;
        const nextDate = new Date(record.nextDate);
        const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
        return daysUntil <= 30;
      }).length;
      
      document.getElementById('recordsBadge').textContent = carRecords.length;
      document.getElementById('alertsBadge').textContent = upcomingCount;
    }
    
    function closeModal() {
      document.getElementById('infoModal').style.display = 'none';
    }
    
    function closeRestoreModal() {
      document.getElementById('restoreModal').style.display = 'none';
      document.getElementById('backupDataInput').value = '';
    }
    
    function showNotification(message, type = 'info') {
      const notification = document.getElementById('notification');
      const messageEl = document.getElementById('notificationMessage');
      const icon = notification.querySelector('.notification-icon i');
      
      messageEl.textContent = message;
      
      icon.className = type === 'success' ? 'fas fa-check-circle' :
                      type === 'warning' ? 'fas fa-exclamation-triangle' :
                      type === 'danger' ? 'fas fa-times-circle' :
                      'fas fa-info-circle';
      
      notification.className = `notification ${type}`;
      notification.classList.add('show');
      
      setTimeout(() => {
        notification.classList.remove('show');
      }, 5000);
    }
    
    function generateReport() {
      const currentCar = getCurrentCar();
      if (!currentCar) {
        showNotification('لطفا ابتدا یک خودرو انتخاب کنید', 'warning');
        return;
      }
      
      const fromDate = document.getElementById('reportFrom').value;
      const toDate = document.getElementById('reportTo').value;
      const reportType = document.getElementById('reportType').value;
      
      let filtered = maintenanceRecords.filter(record => {
        if (record.carId !== currentCarId) return false;
        
        const recordDate = new Date(record.serviceDate);
        const from = new Date(fromDate);
        const to = new Date(toDate);
        
        const dateCondition = recordDate >= from && recordDate <= to;
        const typeCondition = reportType === 'all' || record.serviceType === reportType;
        
        return dateCondition && typeCondition;
      });
      
      const reportResults = document.getElementById('reportResults');
      
      if (filtered.length === 0) {
        reportResults.innerHTML = '<div class="alert-card warning"><i class="fas fa-exclamation-triangle"></i> 📭 هیچ رکوردی در بازه انتخاب شده یافت نشد</div>';
        return;
      }
      
      const totalCost = filtered.reduce((sum, record) => sum + (parseInt(record.cost) || 0), 0);
      const avgCost = Math.round(totalCost / filtered.length);
      const typesCount = {};
      
      filtered.forEach(record => {
        typesCount[record.serviceType] = (typesCount[record.serviceType] || 0) + 1;
      });
      
      let reportHTML = `
        <div class="form-card">
          <div class="card-title" style="margin-bottom: var(--spacing-xl);">
            <i class="fas fa-chart-pie"></i> نتایج گزارش
          </div>
          
          <div class="report-stats">
            <div class="report-stat">
              <div class="report-stat-value">${filtered.length}</div>
              <div class="report-stat-label">تعداد سوابق</div>
            </div>
            <div class="report-stat">
              <div class="report-stat-value">${totalCost.toLocaleString()}</div>
              <div class="report-stat-label">مجموع هزینه</div>
            </div>
            <div class="report-stat">
              <div class="report-stat-value">${avgCost.toLocaleString()}</div>
              <div class="report-stat-label">میانگین هزینه</div>
            </div>
          </div>
          
          <h4 style="margin-top: var(--spacing-xl); margin-bottom: var(--spacing-lg);">
            <i class="fas fa-chart-bar"></i> توزیع بر اساس نوع سرویس
          </h4>
          
          <div class="records-container">
            <table class="records-table">
              <thead>
                <tr>
                  <th>نوع سرویس</th>
                  <th>تعداد</th>
                  <th>مجموع هزینه</th>
                  <th>درصد</th>
                </tr>
              </thead>
              <tbody>
      `;
      
      Object.keys(typesCount).forEach(type => {
        const typeRecords = filtered.filter(r => r.serviceType === type);
        const typeCost = typeRecords.reduce((sum, r) => sum + (parseInt(r.cost) || 0), 0);
        const percentage = Math.round((typeRecords.length / filtered.length) * 100);
        
        reportHTML += `
          <tr>
            <td>${type}</td>
            <td>${typeRecords.length}</td>
            <td>${typeCost.toLocaleString()} تومان</td>
            <td>${percentage}%</td>
          </tr>
        `;
      });
      
      reportHTML += `
              </tbody>
            </table>
          </div>
        </div>
      `;
      
      reportResults.innerHTML = reportHTML;
    }
    
    function exportToExcel() {
      const currentCar = getCurrentCar();
      if (!currentCar) {
        showNotification('لطفا ابتدا یک خودرو انتخاب کنید', 'warning');
        return;
      }
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      
      if (carRecords.length === 0) {
        showNotification('📭 هیچ داده‌ای برای خروجی وجود ندارد', 'warning');
        return;
      }
      
      let csvContent = "نوع\tقطعه/خدمت\tتاریخ\tکارکرد\tهزینه\tنوع تکرار\tتکرار کیلومتر\tتکرار ماه\tتاریخ نوبت بعدی\tوضعیت\tتوضیحات\n";
      
      const today = new Date();
      carRecords.forEach(record => {
        let status = 'انجام شده';
        if (record.nextDate) {
          const nextDate = new Date(record.nextDate);
          const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
          status = daysUntil <= 0 ? 'عقب افتاده' : (daysUntil <= 30 ? 'نزدیک موعد' : 'آینده');
        }
        
        const row = [
          record.serviceType,
          record.itemName,
          record.serviceDate,
          record.odometer,
          record.cost,
          getRepeatTypeText(record.repeatType),
          record.repeatKm,
          record.repeatMonth,
          record.nextDate || '-',
          status,
          record.description || '-'
        ].join("\t");
        
        csvContent += row + "\n";
      });
      
      const blob = new Blob(["\uFEFF" + csvContent], { type: 'text/tab-separated-values;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `نگهداری_خودرو_${currentCar.plate}_${new Date().toISOString().split('T')[0]}.xls`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      
      showNotification('✅ فایل Excel ایجاد شد', 'success');
    }
    
    function exportToCSV() {
      const currentCar = getCurrentCar();
      if (!currentCar) {
        showNotification('لطفا ابتدا یک خودرو انتخاب کنید', 'warning');
        return;
      }
      
      const carRecords = maintenanceRecords.filter(record => record.carId === currentCarId);
      
      if (carRecords.length === 0) {
        showNotification('📭 هیچ داده‌ای برای خروجی وجود ندارد', 'warning');
        return;
      }
      
      let csvContent = "نوع,قطعه/خدمت,تاریخ,کارکرد,هزینه,نوع تکرار,تکرار کیلومتر,تکرار ماه,تاریخ نوبت بعدی,وضعیت,توضیحات\n";
      
      const today = new Date();
      carRecords.forEach(record => {
        let status = 'انجام شده';
        if (record.nextDate) {
          const nextDate = new Date(record.nextDate);
          const daysUntil = Math.ceil((nextDate - today) / (1000 * 60 * 60 * 24));
          status = daysUntil <= 0 ? 'عقب افتاده' : (daysUntil <= 30 ? 'نزدیک موعد' : 'آینده');
        }
        
        const row = [
          `"${record.serviceType}"`,
          `"${record.itemName}"`,
          record.serviceDate,
          record.odometer,
          record.cost,
          `"${getRepeatTypeText(record.repeatType)}"`,
          record.repeatKm,
          record.repeatMonth,
          record.nextDate || '-',
          `"${status}"`,
          `"${record.description || '-'}"`
        ].join(",");
        
        csvContent += row + "\n";
      });
      
      const blob = new Blob(["\uFEFF" + csvContent], { type: 'text/csv;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `نگهداری_خودرو_${currentCar.plate}_${new Date().toISOString().split('T')[0]}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      
      showNotification('✅ فایل CSV ایجاد شد', 'success');
    }
    
    function backupData() {
      const backup = {
        cars,
        maintenanceRecords,
        customServiceTypes,
        currentCarId,
        backupDate: new Date().toISOString(),
        version: '3.0'
      };
      
      const backupStr = JSON.stringify(backup, null, 2);
      const blob = new Blob([backupStr], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `پشتیبان_نگهداری_خودرو_${new Date().toISOString().split('T')[0]}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      
      showNotification('✅ پشتیبان ایجاد شد', 'success');
    }
    
    function restoreData() {
      document.getElementById('restoreModal').style.display = 'flex';
    }
    
    function importBackupData() {
      const backupStr = document.getElementById('backupDataInput').value;
      
      if (!backupStr.trim()) {
        showNotification('لطفا داده پشتیبان را وارد کنید', 'warning');
        return;
      }
      
      try {
        const backup = JSON.parse(backupStr);
        
        if (!backup.cars || !backup.maintenanceRecords) {
          showNotification('فایل پشتیبان معتبر نیست', 'danger');
          return;
        }
        
        if (confirm('با بازیابی داده، اطلاعات فعلی جایگزین می‌شوند. آیا ادامه می‌دهید؟')) {
          cars = backup.cars || [];
          maintenanceRecords = backup.maintenanceRecords || [];
          customServiceTypes = backup.customServiceTypes || [];
          currentCarId = backup.currentCarId || (cars.length > 0 ? cars[0].id : null);
          
          localStorage.setItem('cars', JSON.stringify(cars));
          localStorage.setItem('maintenanceRecords', JSON.stringify(maintenanceRecords));
          localStorage.setItem('customServiceTypes', JSON.stringify(customServiceTypes));
          localStorage.setItem('currentCarId', currentCarId);
          
          updateServiceTypeSelect();
          renderCustomServiceTypes();
          loadCars();
          renderDashboard();
          renderRecords();
          renderAlerts();
          updateAppInfo();
          updateTabBadges();
          
          closeRestoreModal();
          showNotification('✅ داده بازیابی شد', 'success');
        }
      } catch (error) {
        showNotification('خطا در خواندن داده پشتیبان', 'danger');
        console.error('Backup import error:', error);
      }
    }
    
    function clearAllData() {
      if (confirm('⚠️ آیا از حذف تمامی داده‌ها مطمئن هستید؟ این عمل غیرقابل بازگشت است.')) {
        localStorage.clear();
        
        cars = [];
        maintenanceRecords = [];
        customServiceTypes = [];
        currentCarId = null;
        
        initApp();
        showNotification('✅ تمام داده‌ها حذف شدند', 'success');
      }
    }
    
    function updateAppInfo() {
      const totalRecords = maintenanceRecords.length;
      const totalCars = cars.length;
      
      document.getElementById('appRecordsCount').textContent = totalRecords;
      document.getElementById('appCarsCount').textContent = totalCars;
      
      const currentCar = getCurrentCar();
      if (currentCar) {
        document.getElementById('odometer').value = currentCar.odometer || 0;
      }
    }
    
    // ساخت manifest.json داینامیک
    function createManifest() {
      const currentCar = getCurrentCar();
      const appName = currentCar ? `مدیریت ${currentCar.name}` : 'مدیریت خودرو';
      
      const manifest = {
        "name": appName,
        "short_name": "مدیریت خودرو",
        "description": "سیستم جامع مدیریت نگهداری خودرو",
        "start_url": window.location.href,
        "display": "standalone",
        "background_color": "#1e88e5",
        "theme_color": "#1e88e5",
        "orientation": "portrait",
        "icons": [
          {
            "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90' fill='%231e88e5'>🚗</text></svg>",
            "sizes": "any",
            "type": "image/svg+xml"
          }
        ]
      };
      
      // ساخت لینک manifest اگر وجود ندارد
      let manifestLink = document.querySelector('link[rel="manifest"]');
      if (!manifestLink) {
        manifestLink = document.createElement('link');
        manifestLink.rel = 'manifest';
        manifestLink.href = 'data:application/json,' + encodeURIComponent(JSON.stringify(manifest));
        document.head.appendChild(manifestLink);
      }
    }
    
    // اجرای تابع ایجاد manifest پس از بارگذاری
    setTimeout(createManifest, 1000);
  </script>
</body>
</html>
