<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>推し活グッズ管理アプリ</title>
  <style>
    :root {
      --oshi-color: #ff4d8d;
      --bg-color: #f4f6f9;
      --card-bg: #ffffff;
      --text-main: #333333;
      --text-sub: #777777;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Hiragino Kaku Gothic ProN", "Meiryo", sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-main);
      padding-bottom: 85px;
    }

    /* メインアプリ全体（初期設定中は非表示にする） */
    #mainAppWrapper {
      display: block;
    }

    body.setup-mode {
      padding-bottom: 0;
      overflow: hidden;
    }

    body.setup-mode #mainAppWrapper {
      display: none;
    }

    /* ==================== 初期設定ウィザード（オンボーディング） ==================== */
    .onboarding-overlay {
      position: fixed;
      inset: 0;
      background: linear-gradient(135deg, #fff5f8 0%, #eef4ff 100%);
      z-index: 9999;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-y: auto;
    }

    .onboarding-overlay.active {
      display: flex;
    }

    .onboarding-card {
      background: white;
      width: 100%;
      max-width: 480px;
      border-radius: 22px;
      padding: 28px 24px;
      box-shadow: 0 12px 35px rgba(0, 0, 0, 0.12);
      animation: popIn 0.35s ease;
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.95) translateY(10px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }

    .step-indicator {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-bottom: 22px;
    }

    .step-dot {
      width: 32px;
      height: 6px;
      border-radius: 3px;
      background: #e0e0e0;
      transition: background 0.3s;
    }

    .step-dot.active {
      background: var(--oshi-color);
    }

    .ob-step {
      display: none;
    }

    .ob-step.active {
      display: block;
      animation: fadeIn 0.25s ease;
    }

    .ob-title {
      font-size: 1.3rem;
      font-weight: bold;
      text-align: center;
      margin-bottom: 8px;
      color: var(--text-main);
    }

    .ob-desc {
      font-size: 0.88rem;
      color: var(--text-sub);
      text-align: center;
      margin-bottom: 20px;
      line-height: 1.5;
    }

    .ob-field-group {
      margin-bottom: 14px;
    }

    .ob-label {
      display: block;
      font-size: 0.82rem;
      font-weight: bold;
      color: #555;
      margin-bottom: 6px;
    }

    .ob-input {
      width: 100%;
      padding: 12px 14px;
      border: 2px solid #e0e0e0;
      border-radius: 12px;
      font-size: 0.98rem;
      outline: none;
      transition: border-color 0.2s;
    }

    .ob-input:focus {
      border-color: var(--oshi-color);
    }

    .choice-group {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 14px;
    }

    .choice-btn {
      padding: 13px 15px;
      border: 2px solid #e5e7eb;
      border-radius: 12px;
      background: #fafafa;
      text-align: left;
      cursor: pointer;
      transition: all 0.2s;
    }

    .choice-btn.selected {
      border-color: var(--oshi-color);
      background: #fff5f8;
    }

    .choice-btn-title {
      font-weight: bold;
      font-size: 0.95rem;
      margin-bottom: 3px;
    }

    .choice-btn-sub {
      font-size: 0.78rem;
      color: var(--text-sub);
    }

    .member-inputs-wrapper {
      display: none;
      margin-top: 12px;
      padding-top: 12px;
      border-top: 1px dashed #ddd;
    }

    .member-inputs-wrapper.visible {
      display: block;
    }

    .member-list-scroll {
      max-height: 200px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 10px;
      padding-right: 4px;
    }

    .member-input-row {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .member-color-picker {
      width: 42px;
      height: 42px;
      border: 2px solid #e0e0e0;
      border-radius: 10px;
      padding: 2px;
      background: white;
      cursor: pointer;
      flex-shrink: 0;
    }

    .btn-remove-member {
      background: #f0f0f0;
      border: none;
      color: #666;
      width: 34px;
      height: 40px;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
      flex-shrink: 0;
    }

    .btn-remove-member:hover {
      background: #ffe0e0;
      color: #e74c3c;
    }

    .btn-add-member-row {
      width: 100%;
      padding: 9px;
      background: #f4f6f9;
      border: 1px dashed #bbb;
      border-radius: 8px;
      color: #444;
      font-size: 0.86rem;
      font-weight: bold;
      cursor: pointer;
    }

    .btn-add-member-row:hover {
      background: #eaeef5;
    }

    .ob-color-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      justify-items: center;
      margin-bottom: 18px;
    }

    .ob-color-circle {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 3px solid transparent;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(0,0,0,0.15);
      transition: transform 0.2s;
    }

    .ob-color-circle:hover {
      transform: scale(1.1);
    }

    .ob-btn-row {
      display: flex;
      gap: 10px;
      margin-top: 22px;
    }

    .ob-btn-back {
      flex: 1;
      padding: 13px;
      border: 1px solid #ddd;
      background: white;
      border-radius: 12px;
      font-weight: bold;
      color: #666;
      cursor: pointer;
    }

    .ob-btn-next {
      flex: 2;
      padding: 13px;
      border: none;
      background: var(--oshi-color);
      color: white;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: bold;
      cursor: pointer;
      transition: opacity 0.2s, background 0.3s;
    }

    .ob-btn-next:hover {
      opacity: 0.92;
    }

    /* ==================== メインアプリUI ==================== */
    header {
      background-color: var(--oshi-color);
      color: white;
      padding: 12px 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.12);
      position: sticky;
      top: 0;
      z-index: 100;
      transition: background-color 0.3s;
    }

    .header-inner {
      max-width: 850px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .group-selector-area {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .group-select {
      background: rgba(255, 255, 255, 0.22);
      color: white;
      border: 1px solid rgba(255, 255, 255, 0.6);
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 0.95rem;
      font-weight: bold;
      cursor: pointer;
      outline: none;
    }

    .group-select option {
      color: #333;
      background: white;
    }

    .btn-header-icon {
      background: rgba(255, 255, 255, 0.25);
      border: 1px solid rgba(255, 255, 255, 0.6);
      color: white;
      padding: 4px 10px;
      height: 30px;
      border-radius: 15px;
      font-size: 0.8rem;
      font-weight: bold;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .btn-header-icon:hover {
      background: rgba(255, 255, 255, 0.4);
    }

    .color-picker-area {
      display: flex;
      align-items: center;
      gap: 5px;
      background: rgba(255, 255, 255, 0.2);
      padding: 5px 10px;
      border-radius: 20px;
    }

    .color-dot {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      border: 2px solid white;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .color-dot:hover {
      transform: scale(1.15);
    }

    input[type="color"].header-color-input {
      width: 22px;
      height: 22px;
      border: none;
      background: none;
      cursor: pointer;
    }

    .container {
      max-width: 850px;
      margin: 18px auto;
      padding: 0 16px;
    }

    .tab-view {
      display: none;
    }

    .tab-view.active {
      display: block;
      animation: fadeIn 0.2s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .section-heading {
      font-size: 1.15rem;
      font-weight: bold;
      margin-bottom: 14px;
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .card {
      background: var(--card-bg);
      padding: 18px;
      border-radius: 14px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      margin-bottom: 16px;
    }

    /* ===== 1. ホーム（記録）タブ ===== */
    .user-welcome-banner {
      background: var(--card-bg);
      padding: 14px 16px;
      border-radius: 14px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .user-banner-left {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .user-avatar-sm {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      object-fit: cover;
      background: #f0f2f5;
      border: 2px solid var(--oshi-color);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.3rem;
      flex-shrink: 0;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-bottom: 16px;
    }

    .stat-box {
      background: var(--card-bg);
      padding: 14px 10px;
      border-radius: 12px;
      text-align: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
    }

    .stat-num {
      font-size: 1.4rem;
      font-weight: bold;
      color: var(--oshi-color);
      margin-bottom: 4px;
    }

    .stat-label {
      font-size: 0.78rem;
      color: var(--text-sub);
    }

    .progress-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 8px;
    }

    .progress-title {
      font-weight: bold;
      font-size: 0.95rem;
    }

    .progress-stats {
      font-size: 1.15rem;
      font-weight: bold;
      color: var(--oshi-color);
    }

    .progress-bar-bg {
      width: 100%;
      height: 12px;
      background-color: #e9ecef;
      border-radius: 6px;
      overflow: hidden;
    }

    .progress-bar-fill {
      height: 100%;
      width: 0%;
      background-color: var(--oshi-color);
      transition: width 0.4s ease, background-color 0.3s;
    }

    .series-summary-item {
      padding: 10px 0;
      border-bottom: 1px solid #f0f0f0;
    }

    .series-summary-item:last-child {
      border-bottom: none;
    }

    .series-summary-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.9rem;
      margin-bottom: 6px;
    }

    /* ===== 2. 推し一覧タブ ===== */
    .add-oshi-inline {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
      align-items: center;
    }

    .oshi-list-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 14px;
    }

    .oshi-profile-card {
      background: var(--card-bg);
      border-radius: 14px;
      padding: 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      border-top: 5px solid var(--oshi-color);
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
    }

    .oshi-profile-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }

    .oshi-card-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 4px;
    }

    .oshi-card-group {
      font-size: 0.75rem;
      color: var(--text-sub);
    }

    .menkara-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      border: 1px solid rgba(0,0,0,0.15);
      display: inline-block;
    }

    .oshi-card-name {
      font-size: 1.15rem;
      font-weight: bold;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .oshi-card-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      color: var(--text-sub);
      margin-bottom: 8px;
    }

    /* ===== 3. グッズ一覧タブ ===== */
    .form-title {
      font-size: 1rem;
      font-weight: bold;
      margin-bottom: 12px;
      color: var(--oshi-color);
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 10px;
    }

    @media (max-width: 550px) {
      .form-grid {
        grid-template-columns: 1fr;
      }
    }

    input[type="text"], input[type="number"], textarea, select.form-input {
      width: 100%;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 0.92rem;
    }

    .oshi-input-with-color {
      display: flex;
      gap: 6px;
      align-items: center;
    }

    .file-input-wrapper {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 12px;
      font-size: 0.85rem;
      color: var(--text-sub);
    }

    .btn-add {
      width: 100%;
      padding: 12px;
      background-color: var(--oshi-color);
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: bold;
      cursor: pointer;
      transition: opacity 0.2s, background-color 0.3s;
    }

    .btn-add:hover {
      opacity: 0.9;
    }

    .filter-section {
      background: var(--card-bg);
      padding: 14px 16px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.05);
      margin-bottom: 16px;
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .filter-row {
      display: flex;
      align-items: center;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 2px;
    }

    .filter-label {
      font-size: 0.78rem;
      font-weight: bold;
      color: var(--text-sub);
      min-width: 54px;
      white-space: nowrap;
    }

    .filter-btn {
      padding: 5px 12px;
      border: 1px solid #ddd;
      background: #f9f9f9;
      border-radius: 16px;
      font-size: 0.8rem;
      cursor: pointer;
      white-space: nowrap;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .filter-btn.active {
      background-color: var(--oshi-color);
      color: white;
      border-color: var(--oshi-color);
      font-weight: bold;
    }

    .goods-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
      gap: 14px;
    }

    .goods-card {
      background: var(--card-bg);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 6px rgba(0,0,0,0.06);
      display: flex;
      flex-direction: column;
      border: 2px solid transparent;
    }

    .goods-card.owned {
      border-color: var(--oshi-color);
    }

    .goods-img {
      width: 100%;
      height: 150px;
      object-fit: cover;
      background-color: #f0f0f0;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #aaa;
      font-size: 0.85rem;
    }

    .goods-body {
      padding: 12px;
      flex-grow: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .badge-row {
      display: flex;
      align-items: center;
      gap: 5px;
      margin-bottom: 6px;
      flex-wrap: wrap;
    }

    .group-badge {
      background-color: #333;
      color: white;
      font-size: 0.68rem;
      padding: 2px 7px;
      border-radius: 10px;
    }

    .oshi-badge {
      background-color: var(--oshi-color);
      color: white;
      font-size: 0.7rem;
      font-weight: bold;
      padding: 2px 8px;
      border-radius: 10px;
      text-shadow: 0 1px 2px rgba(0,0,0,0.25);
    }

    .category-badge {
      background-color: #eef1f5;
      color: #444;
      font-size: 0.7rem;
      font-weight: bold;
      padding: 2px 8px;
      border-radius: 10px;
    }

    .goods-series {
      font-size: 0.75rem;
      color: var(--text-sub);
      margin-bottom: 4px;
    }

    .goods-name {
      font-weight: bold;
      font-size: 1rem;
      margin-bottom: 10px;
      word-break: break-word;
    }

    .status-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      gap: 6px;
    }

    .status-select {
      padding: 6px;
      font-size: 0.82rem;
      border-radius: 6px;
      font-weight: bold;
      border: 1px solid #ddd;
    }

    .count-box {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .count-btn {
      width: 26px;
      height: 26px;
      border: 1px solid #ddd;
      background: #f9f9f9;
      border-radius: 6px;
      cursor: pointer;
      font-weight: bold;
    }

    .count-num {
      font-weight: bold;
      min-width: 20px;
      text-align: center;
      font-size: 0.9rem;
    }

    .card-footer {
      display: flex;
      justify-content: flex-end;
      border-top: 1px solid #f0f0f0;
      padding-top: 8px;
    }

    .btn-delete {
      background: none;
      border: none;
      color: #999;
      font-size: 0.75rem;
      cursor: pointer;
    }

    .btn-delete:hover {
      color: #e74c3c;
    }

    .empty-msg {
      text-align: center;
      color: var(--text-sub);
      padding: 36px 16px;
      grid-column: 1 / -1;
      background: var(--card-bg);
      border-radius: 12px;
    }

    /* ===== 4. 設定（マイページ）タブ ===== */
    .profile-header-box {
      display: flex;
      align-items: center;
      gap: 16px;
      margin-bottom: 16px;
    }

    .profile-avatar-lg {
      width: 72px;
      height: 72px;
      border-radius: 50%;
      object-fit: cover;
      background: #f0f2f5;
      border: 3px solid var(--oshi-color);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
      flex-shrink: 0;
    }

    .settings-field {
      margin-bottom: 12px;
    }

    .settings-label {
      display: block;
      font-size: 0.82rem;
      font-weight: bold;
      color: #555;
      margin-bottom: 5px;
    }

    .manage-list-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid #f0f0f0;
    }

    .manage-list-item:last-child {
      border-bottom: none;
    }

    .btn-outline {
      width: 100%;
      padding: 11px;
      border: 1px solid #ddd;
      background: #fafafa;
      border-radius: 8px;
      font-size: 0.92rem;
      font-weight: bold;
      color: #444;
      cursor: pointer;
      margin-bottom: 10px;
    }

    .btn-outline:hover {
      background: #f0f0f0;
    }

    .btn-danger-outline {
      width: 100%;
      padding: 11px;
      border: 1px solid #f5c2c7;
      background: #fff5f5;
      border-radius: 8px;
      font-size: 0.92rem;
      font-weight: bold;
      color: #dc3545;
      cursor: pointer;
    }

    .btn-danger-outline:hover {
      background: #ffe3e6;
    }

    /* ===== 下部ナビゲーションバー（4タブ） ===== */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      width: 100%;
      background-color: #ffffff;
      border-top: 1px solid #e5e7eb;
      display: flex;
      justify-content: space-around;
      padding: 8px 0 10px;
      box-shadow: 0 -2px 10px rgba(0,0,0,0.06);
      z-index: 200;
    }

    .nav-item {
      background: none;
      border: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      color: #888888;
      font-size: 0.72rem;
      font-weight: bold;
      cursor: pointer;
      flex: 1;
      transition: color 0.2s;
    }

    .nav-item .nav-icon {
      font-size: 1.25rem;
    }

    .nav-item.active {
      color: var(--oshi-color);
    }
  </style>
</head>
<body>

  <!-- ==================== 初回セットアップ画面（4ステップ） ==================== -->
  <div id="onboardingOverlay" class="onboarding-overlay">
    <div class="onboarding-card">
      <div class="step-indicator">
        <div class="step-dot active" id="dot-1"></div>
        <div class="step-dot" id="dot-2"></div>
        <div class="step-dot" id="dot-3"></div>
        <div class="step-dot" id="dot-4"></div>
      </div>

      <!-- Step 1: あなた自身のこと（名前・年齢） -->
      <div class="ob-step active" id="ob-step-1">
        <div class="ob-title">👋 ようこそ！</div>
        <div class="ob-desc">まずはあなた自身のことを教えてください。<br>（後から「設定」タブでいつでも変更できます）</div>

        <div class="ob-field-group">
          <label class="ob-label">あなたの名前（ニックネーム）</label>
          <input type="text" id="obUserName" class="ob-input" placeholder="例：みさき">
        </div>

        <div class="ob-field-group">
          <label class="ob-label">年齢（任意）</label>
          <input type="number" id="obUserAge" class="ob-input" min="0" max="120" placeholder="例：20">
        </div>

        <div class="ob-btn-row">
          <button class="ob-btn-next" onclick="goObStep(2)">次へ進む →</button>
        </div>
      </div>

      <!-- Step 2: グループ・作品名 -->
      <div class="ob-step" id="ob-step-2">
        <div class="ob-title">✨ 応援しているグループは？</div>
        <div class="ob-desc">推し活を記録したいグループ名<br>（またはバンド名・作品名）を入力してください。</div>
        <input type="text" id="obGroupName" class="ob-input" placeholder="例：〇〇グループ、△△バンド">
        <div class="ob-btn-row">
          <button class="ob-btn-back" onclick="goObStep(1)">← 戻る</button>
          <button class="ob-btn-next" onclick="goObStep(3)">次へ進む →</button>
        </div>
      </div>

      <!-- Step 3: メンバー登録の有無 ＆ 無制限追加（メンカラ付き） -->
      <div class="ob-step" id="ob-step-3">
        <div class="ob-title">💖 メンバーとメンカラを登録</div>
        <div class="ob-desc">メンバーの名前とメンバーカラー（右の色枠）を<br>上限なしで何人分でも登録できます。</div>

        <div class="choice-group">
          <div class="choice-btn selected" id="choiceYes" onclick="selectMemberMode(true)">
            <div class="choice-btn-title">🙋‍♂️ メンバーを登録する（メンカラも選択）</div>
            <div class="choice-btn-sub">アイドルやアニメなど、メンバーごとにグッズを分けたい場合</div>
          </div>
          <div class="choice-btn" id="choiceNo" onclick="selectMemberMode(false)">
            <div class="choice-btn-title">🎸 メンバー登録はスキップする</div>
            <div class="choice-btn-sub">バンドや箱推しなど、グループ全体でグッズを管理する場合</div>
          </div>
        </div>

        <div class="member-inputs-wrapper visible" id="memberInputsWrapper">
          <div style="font-size: 0.78rem; color: var(--text-sub); margin-bottom: 6px; display: flex; justify-content: space-between;">
            <span>メンバー名</span>
            <span>メンカラ選択 🎨</span>
          </div>
          <div class="member-list-scroll" id="obMemberList"></div>
          <button type="button" class="btn-add-member-row" onclick="addObMemberInput()">＋ メンバー入力欄を追加する</button>
        </div>

        <div class="ob-btn-row">
          <button class="ob-btn-back" onclick="goObStep(2)">← 戻る</button>
          <button class="ob-btn-next" onclick="goObStep(4)">次へ進む →</button>
        </div>
      </div>

      <!-- Step 4: 全体の基本テーマカラー選択 -->
      <div class="ob-step" id="ob-step-4">
        <div class="ob-title">🎨 テーマカラーを選ぼう</div>
        <div class="ob-desc">アプリの基本カラーを選んでください。<br>※個別メンバーを選んだときは自動でそのメンカラに切り替わります！</div>

        <div class="ob-color-grid">
          <div class="ob-color-circle" style="background:#ff4d8d;" onclick="changeTheme('#ff4d8d')"></div>
          <div class="ob-color-circle" style="background:#e63946;" onclick="changeTheme('#e63946')"></div>
          <div class="ob-color-circle" style="background:#ff7b00;" onclick="changeTheme('#ff7b00')"></div>
          <div class="ob-color-circle" style="background:#ffbe0b;" onclick="changeTheme('#ffbe0b')"></div>
          <div class="ob-color-circle" style="background:#2ec4b6;" onclick="changeTheme('#2ec4b6')"></div>
          <div class="ob-color-circle" style="background:#3a86ff;" onclick="changeTheme('#3a86ff')"></div>
          <div class="ob-color-circle" style="background:#8338ec;" onclick="changeTheme('#8338ec')"></div>
          <div class="ob-color-circle" style="background:#2b2d42;" onclick="changeTheme('#2b2d42')"></div>
        </div>

        <div style="text-align: center; font-size: 0.85rem; color: var(--text-sub);">
          好きな色を細かく選ぶ： <input type="color" id="obCustomColor" value="#ff4d8d" onchange="changeTheme(this.value)">
        </div>

        <div class="ob-btn-row">
          <button class="ob-btn-back" onclick="goObStep(3)">← 戻る</button>
          <button class="ob-btn-next" onclick="finishOnboarding()">✨ アプリを始める！</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== メインアプリ画面全体 ==================== -->
  <div id="mainAppWrapper">
    <!-- 上部ヘッダー -->
    <header>
      <div class="header-inner">
        <div class="group-selector-area">
          <span style="font-size: 1.1rem;">✨</span>
          <select id="groupSelect" class="group-select" onchange="changeGroup(this.value)">
            <option value="all">すべてのグループ</option>
          </select>
          <button class="btn-header-icon" onclick="openOnboarding(true)" title="新しいグループをセットアップ">＋ グループ追加</button>
        </div>

        <div class="color-picker-area" title="テーマ色を変更">
          <span style="font-size: 0.78rem;">テーマ色:</span>
          <div class="color-dot" style="background:#ff4d8d;" onclick="changeTheme('#ff4d8d')"></div>
          <div class="color-dot" style="background:#e63946;" onclick="changeTheme('#e63946')"></div>
          <div class="color-dot" style="background:#3a86ff;" onclick="changeTheme('#3a86ff')"></div>
          <div class="color-dot" style="background:#2ec4b6;" onclick="changeTheme('#2ec4b6')"></div>
          <div class="color-dot" style="background:#ffbe0b;" onclick="changeTheme('#ffbe0b')"></div>
          <div class="color-dot" style="background:#8338ec;" onclick="changeTheme('#8338ec')"></div>
          <input type="color" class="header-color-input" id="customColor" value="#ff4d8d" onchange="changeTheme(this.value)">
        </div>
      </div>
    </header>

    <div class="container">

      <!-- ==================== 1. 記録（ホーム）画面 ==================== -->
      <div id="view-home" class="tab-view active">
        <!-- プロフィールバナー -->
        <div class="user-welcome-banner" onclick="switchTab('settings')" style="cursor: pointer;" title="タップしてプロフィール編集">
          <div class="user-banner-left">
            <div id="homeUserAvatar" class="user-avatar-sm">👤</div>
            <div>
              <div style="font-weight: bold; font-size: 1rem;" id="homeUserGreeting">ゲストさんの推し活手帳</div>
              <div style="font-size: 0.78rem; color: var(--text-sub);" id="homeUserBio">タップしてプロフィールを設定できます</div>
            </div>
          </div>
          <span style="font-size: 0.8rem; color: var(--oshi-color); font-weight: bold;">編集 ›</span>
        </div>

        <div class="section-heading">
          <span id="homeHeading">📊 推し活の記録（全体）</span>
        </div>

        <div class="stats-grid">
          <div class="stat-box">
            <div class="stat-num" id="statTotalTypes">0</div>
            <div class="stat-label">登録グッズ種類</div>
          </div>
          <div class="stat-box">
            <div class="stat-num" id="statOwnedTypes">0</div>
            <div class="stat-label">所持済み種類</div>
          </div>
          <div class="stat-box">
            <div class="stat-num" id="statTotalCount">0</div>
            <div class="stat-label">総所持個数</div>
          </div>
        </div>

        <div class="card">
          <div class="progress-header">
            <span class="progress-title" id="homeProgressLabel">コレクション達成率</span>
            <span class="progress-stats" id="homeProgressText">0 / 0 種 (0%)</span>
          </div>
          <div class="progress-bar-bg">
            <div class="progress-bar-fill" id="homeProgressBar"></div>
          </div>
        </div>

        <div class="card">
          <div class="progress-title" style="margin-bottom: 10px;">🎪 ツアー・イベント別の達成状況</div>
          <div id="seriesSummaryList">
            <div style="color: var(--text-sub); font-size: 0.85rem;">まだデータがありません。「グッズ一覧」から登録してみましょう！</div>
          </div>
        </div>
      </div>

      <!-- ==================== 2. 推し一覧画面 ==================== -->
      <div id="view-oshi" class="tab-view">
        <div class="section-heading">
          <span id="oshiHeading">💖 推し一覧</span>
          <span style="font-size: 0.8rem; color: var(--text-sub); font-weight: normal;">タップでグッズ＆メンカラ表示</span>
        </div>

        <div class="add-oshi-inline">
          <input type="text" id="newOshiDirectInput" placeholder="新しいメンバー名を追加（例：〇〇くん）">
          <input type="color" id="newOshiDirectColor" class="member-color-picker" value="#ff4d8d" title="メンカラを選択">
          <button class="btn-add" style="width: auto; padding: 0 18px; height: 42px; white-space: nowrap;" onclick="addOshiDirectly()">＋ 追加</button>
        </div>

        <div class="oshi-list-grid" id="oshiListGrid"></div>
      </div>

      <!-- ==================== 3. グッズ一覧画面 ==================== -->
      <div id="view-goods" class="tab-view">
        <div class="card">
          <div class="form-title" onclick="toggleAddForm()">
            <span>＋ 新しいグッズを登録する</span>
            <span id="formToggleIcon" style="font-size: 0.85rem;">▲ 閉じる</span>
          </div>
          <div id="addFormBody">
            <div class="form-grid">
              <input type="text" id="goodsGroup" class="form-input" list="groupSuggestions" placeholder="グループ・作品名">
              <datalist id="groupSuggestions"></datalist>

              <div class="oshi-input-with-color">
                <input type="text" id="goodsOshi" class="form-input" list="oshiSuggestions" placeholder="推し・メンバー名（空欄ならグループ全体）" oninput="syncGoodsOshiColor(this.value)">
                <input type="color" id="goodsOshiColor" class="member-color-picker" value="#ff4d8d" title="メンカラ">
              </div>
              <datalist id="oshiSuggestions"></datalist>

              <input type="text" id="goodsSeries" class="form-input" list="seriesSuggestions" placeholder="ツアー・イベント名（例：2026夏ツアー）">
              <datalist id="seriesSuggestions"></datalist>

              <input type="text" id="goodsCategory" class="form-input" list="categorySuggestions" placeholder="種類（例：缶バッジ、トレカ、アクスタ）">
              <datalist id="categorySuggestions">
                <option value="缶バッジ">
                <option value="トレカ・チェキ">
                <option value="アクスタ">
                <option value="ぬいぐるみ">
                <option value="うちわ・ペンラ">
                <option value="クリアファイル・紙類">
                <option value="その他">
              </datalist>

              <input type="text" id="goodsName" class="form-input" placeholder="グッズ詳細名（例：等身 A、ロゴTシャツ）" required>

              <select id="goodsStatus" class="form-input">
                <option value="unowned">未所持（欲しい）</option>
                <option value="owned">所持済み</option>
                <option value="trade">交換求</option>
                <option value="give">譲渡・交換出可</option>
              </select>

              <input type="number" id="goodsCount" class="form-input" value="0" min="0" placeholder="所持数">
            </div>
            <div class="file-input-wrapper">
              <label for="goodsImage">📷 写真を選択（任意）:</label>
              <input type="file" id="goodsImage" accept="image/*">
            </div>
            <button class="btn-add" onclick="addGoods()">リストに追加</button>
          </div>
        </div>

        <div class="filter-section">
          <div class="filter-row" id="oshiFilterRow">
            <span class="filter-label">推し別:</span>
          </div>
          <div class="filter-row" id="seriesFilterRow">
            <span class="filter-label">ツアー別:</span>
          </div>
          <div class="filter-row" id="categoryFilterRow">
            <span class="filter-label">種類別:</span>
          </div>
          <div class="filter-row">
            <span class="filter-label">状態別:</span>
            <button class="filter-btn active" onclick="setStatusFilter('all', this)">すべて</button>
            <button class="filter-btn" onclick="setStatusFilter('unowned', this)">未所持</button>
            <button class="filter-btn" onclick="setStatusFilter('owned', this)">所持済み</button>
            <button class="filter-btn" onclick="setStatusFilter('trade', this)">交換求</button>
            <button class="filter-btn" onclick="setStatusFilter('give', this)">譲渡・出可</button>
          </div>
        </div>

        <div class="goods-grid" id="goodsGrid"></div>
      </div>

      <!-- ==================== 4. 設定（マイページ）画面 ==================== -->
      <div id="view-settings" class="tab-view">
        <div class="section-heading">
          <span>⚙️ マイページ・設定</span>
        </div>

        <!-- 自分のプロフィールカード -->
        <div class="card">
          <div class="progress-title" style="margin-bottom: 14px; color: var(--oshi-color);">👤 あなたのプロフィール</div>

          <div class="profile-header-box">
            <div id="settingsAvatarPreview" class="profile-avatar-lg">👤</div>
            <div style="flex: 1;">
              <label class="settings-label">アイコン画像を変更（任意）</label>
              <input type="file" id="settingsAvatarInput" accept="image/*" style="font-size: 0.82rem;" onchange="updateUserAvatar(this)">
            </div>
          </div>

          <div class="settings-field">
            <label class="settings-label">名前（ニックネーム）</label>
            <input type="text" id="settingsUserName" placeholder="例：みさき">
          </div>

          <div class="settings-field">
            <label class="settings-label">年齢（任意）</label>
            <input type="number" id="settingsUserAge" min="0" max="120" placeholder="例：20">
          </div>

          <div class="settings-field">
            <label class="settings-label">推し活メモ・自己紹介（任意）</label>
            <input type="text" id="settingsUserBio" placeholder="例：同担歓迎！郵送・会場手渡し対応できます">
          </div>

          <button class="btn-add" onclick="saveUserProfile()">プロフィールを保存する</button>
        </div>

        <!-- 登録済みグループ・メンバー管理 -->
        <div class="card">
          <div class="progress-title" style="margin-bottom: 10px;">📋 登録中のグループ・メンバー管理</div>
          <div id="settingsManageList" style="font-size: 0.88rem;"></div>
        </div>

        <!-- アプリ操作・初期化 -->
        <div class="card">
          <div class="progress-title" style="margin-bottom: 12px;">🛠 アプリ設定・データ管理</div>
          <button class="btn-outline" onclick="openOnboarding(false)">🔄 最初の初期設定画面からやり直す</button>
          <button class="btn-danger-outline" onclick="resetAllData()">🗑 すべてのデータを消去して初期化する</button>
        </div>
      </div>

    </div>

    <!-- 下部ナビゲーションバー（4タブ） -->
    <nav class="bottom-nav">
      <button class="nav-item active" id="nav-home" onclick="switchTab('home')">
        <span class="nav-icon">📊</span>
        <span>記録</span>
      </button>
      <button class="nav-item" id="nav-oshi" onclick="switchTab('oshi')">
        <span class="nav-icon">💖</span>
        <span>推し一覧</span>
      </button>
      <button class="nav-item" id="nav-goods" onclick="switchTab('goods')">
        <span class="nav-icon">📦</span>
        <span>グッズ一覧</span>
      </button>
      <button class="nav-item" id="nav-settings" onclick="switchTab('settings')">
        <span class="nav-icon">⚙️</span>
        <span>設定</span>
      </button>
    </nav>
  </div>

  <script>
    let goodsList = JSON.parse(localStorage.getItem('oshiGoodsList')) || [];
    let savedGroups = JSON.parse(localStorage.getItem('oshiGroups')) || [];
    let savedMembers = JSON.parse(localStorage.getItem('oshiMembers')) || [];
    let userProfile = JSON.parse(localStorage.getItem('oshiUserProfile')) || {
      name: '',
      age: '',
      bio: '',
      avatar: null
    };
    let currentGroup = localStorage.getItem('currentOshiGroup') || 'all';
    let isSetupDone = localStorage.getItem('oshiSetupDone') === 'true';

    let currentTab = 'home';
    let currentOshiFilter = 'all';
    let currentSeriesFilter = 'all';
    let currentCategoryFilter = 'all';
    let currentStatusFilter = 'all';
    let isFormOpen = true;
    let obUseMembers = true;

    const presetColors = ['#ff4d8d', '#e63946', '#3a86ff', '#2ec4b6', '#ffbe0b', '#8338ec', '#ff7b00', '#2b2d42'];

    // 初期テーマ読み込み
    const savedColor = localStorage.getItem('oshiThemeColor');
    if (savedColor) {
      changeTheme(savedColor);
    }

    // 初回起動判定：未完了ならメイン画面を隠して初期設定画面を表示
    if (!isSetupDone && savedGroups.length === 0 && goodsList.length === 0) {
      openOnboarding(false);
    }

    function getMemberColor(oshiName, groupName = null) {
      if (!oshiName || oshiName === 'グループ全体') return null;
      const match = savedMembers.find(m =>
        m.name === oshiName && (!groupName || groupName === 'all' || m.group === groupName)
      );
      return match && match.color ? match.color : null;
    }

    // ==================== オンボーディング制御 ====================
    function openOnboarding(isAddingExtraGroup = false) {
      // すでにプロフィールがあればStep1に事前入力（新規グループ追加時はStep2からでもOKだが、最初から確認できるようStep1にセット）
      document.getElementById('obUserName').value = userProfile.name || '';
      document.getElementById('obUserAge').value = userProfile.age || '';
      document.getElementById('obGroupName').value = '';

      selectMemberMode(true);
      const list = document.getElementById('obMemberList');
      list.innerHTML = '';
      addObMemberInput();

      // 追加グループ時はStep2（グループ入力）からスタート、初回はStep1からスタート
      goObStep(isAddingExtraGroup ? 2 : 1);

      document.body.classList.add('setup-mode');
      document.getElementById('onboardingOverlay').classList.add('active');
    }

    function goObStep(stepNum) {
      if (stepNum === 3) {
        const gName = document.getElementById('obGroupName').value.trim();
        if (!gName) {
          alert('グループ名（または作品名）を入力してください！');
          return;
        }
      }

      document.querySelectorAll('.ob-step').forEach(s => s.classList.remove('active'));
      document.getElementById(`ob-step-${stepNum}`).classList.add('active');

      for (let i = 1; i <= 4; i++) {
        document.getElementById(`dot-${i}`).classList.toggle('active', i <= stepNum);
      }
    }

    function selectMemberMode(useMembers) {
      obUseMembers = useMembers;
      document.getElementById('choiceYes').classList.toggle('selected', useMembers);
      document.getElementById('choiceNo').classList.toggle('selected', !useMembers);
      document.getElementById('memberInputsWrapper').classList.toggle('visible', useMembers);
    }

    function addObMemberInput() {
      const list = document.getElementById('obMemberList');
      const count = list.children.length + 1;
      const defaultColor = presetColors[(count - 1) % presetColors.length];
      const row = document.createElement('div');
      row.className = 'member-input-row';
      row.innerHTML = `
        <input type="text" class="ob-input ob-member-field" placeholder="メンバー ${count} 人目の名前">
        <input type="color" class="member-color-picker ob-member-color" value="${defaultColor}" title="メンカラを選択">
        <button type="button" class="btn-remove-member" onclick="removeObMemberInput(this)" title="削除">✕</button>
      `;
      list.appendChild(row);
      list.scrollTop = list.scrollHeight;
    }

    function removeObMemberInput(btn) {
      const list = document.getElementById('obMemberList');
      if (list.children.length > 1) {
        btn.parentElement.remove();
      } else {
        btn.parentElement.querySelector('input[type="text"]').value = '';
      }
    }

    function finishOnboarding() {
      // Step 1のユーザープロフィール保存
      const uName = document.getElementById('obUserName').value.trim();
      const uAge = document.getElementById('obUserAge').value.trim();
      if (uName) userProfile.name = uName;
      if (uAge) userProfile.age = uAge;
      localStorage.setItem('oshiUserProfile', JSON.stringify(userProfile));

      // Step 2 & 3のグループ・メンバー保存
      const gName = document.getElementById('obGroupName').value.trim();
      if (gName) {
        if (!savedGroups.includes(gName)) {
          savedGroups.push(gName);
          localStorage.setItem('oshiGroups', JSON.stringify(savedGroups));
        }

        if (obUseMembers) {
          const rows = document.querySelectorAll('#obMemberList .member-input-row');
          rows.forEach(row => {
            const mName = row.querySelector('.ob-member-field').value.trim();
            const mColor = row.querySelector('.ob-member-color').value;
            if (mName) {
              const existingIdx = savedMembers.findIndex(m => m.group === gName && m.name === mName);
              if (existingIdx >= 0) {
                savedMembers[existingIdx].color = mColor;
              } else {
                savedMembers.push({ group: gName, name: mName, color: mColor });
              }
            }
          });
          localStorage.setItem('oshiMembers', JSON.stringify(savedMembers));
        }

        currentGroup = gName;
        localStorage.setItem('currentOshiGroup', currentGroup);
      }

      isSetupDone = true;
      localStorage.setItem('oshiSetupDone', 'true');

      // 初期設定画面を閉じてメイン画面を表示
      document.getElementById('onboardingOverlay').classList.remove('active');
      document.body.classList.remove('setup-mode');

      if (currentGroup !== 'all') {
        document.getElementById('goodsGroup').value = currentGroup;
      }

      switchTab('home');
    }

    // ==================== メイン機能 ====================
    function changeTheme(color) {
      document.documentElement.style.setProperty('--oshi-color', color);
      const custom1 = document.getElementById('customColor');
      const custom2 = document.getElementById('obCustomColor');
      const goodsColor = document.getElementById('goodsOshiColor');
      if (custom1) custom1.value = color;
      if (custom2) custom2.value = color;
      if (goodsColor && !document.getElementById('goodsOshi').value) goodsColor.value = color;
      localStorage.setItem('oshiThemeColor', color);
    }

    function switchTab(tabName) {
      currentTab = tabName;
      document.querySelectorAll('.tab-view').forEach(v => v.classList.remove('active'));
      document.getElementById(`view-${tabName}`).classList.add('active');

      document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
      document.getElementById(`nav-${tabName}`).classList.add('active');

      renderAll();
    }

    function toggleAddForm() {
      isFormOpen = !isFormOpen;
      document.getElementById('addFormBody').style.display = isFormOpen ? 'block' : 'none';
      document.getElementById('formToggleIcon').textContent = isFormOpen ? '▲ 閉じる' : '▼ 開く';
    }

    function changeGroup(groupVal) {
      currentGroup = groupVal;
      localStorage.setItem('currentOshiGroup', currentGroup);

      currentOshiFilter = 'all';
      currentSeriesFilter = 'all';
      currentCategoryFilter = 'all';

      if (currentGroup !== 'all') {
        document.getElementById('goodsGroup').value = currentGroup;
      }

      renderAll();
    }

    function updateGroupDropdown() {
      const itemGroups = goodsList.map(g => g.group).filter(Boolean);
      const memberGroups = savedMembers.map(m => m.group).filter(Boolean);
      const allGroups = [...new Set([...savedGroups, ...itemGroups, ...memberGroups])];

      if (currentGroup !== 'all' && !allGroups.includes(currentGroup)) {
        currentGroup = 'all';
      }

      const select = document.getElementById('groupSelect');
      select.innerHTML = `<option value="all">すべてのグループ</option>` +
        allGroups.map(g => `<option value="${escapeHtml(g)}" ${currentGroup === g ? 'selected' : ''}>${escapeHtml(g)}</option>`).join('');

      document.getElementById('groupSuggestions').innerHTML =
        allGroups.map(g => `<option value="${escapeHtml(g)}">`).join('');
    }

    function addOshiDirectly() {
      const input = document.getElementById('newOshiDirectInput');
      const colorInput = document.getElementById('newOshiDirectColor');
      const name = input.value.trim();
      const color = colorInput.value;
      if (!name) return;

      const targetGroup = currentGroup !== 'all' ? currentGroup : (savedGroups[0] || 'グループ未設定');
      const existingIdx = savedMembers.findIndex(m => m.group === targetGroup && m.name === name);
      if (existingIdx >= 0) {
        savedMembers[existingIdx].color = color;
      } else {
        savedMembers.push({ group: targetGroup, name: name, color: color });
      }
      localStorage.setItem('oshiMembers', JSON.stringify(savedMembers));

      input.value = '';
      colorInput.value = presetColors[savedMembers.length % presetColors.length];
      renderAll();
    }

    function syncGoodsOshiColor(name) {
      const trimmed = name.trim();
      const color = getMemberColor(trimmed, currentGroup);
      if (color) {
        document.getElementById('goodsOshiColor').value = color;
      }
    }

    function resizeImage(file, maxWidth = 400) {
      return new Promise((resolve) => {
        if (!file) {
          resolve(null);
          return;
        }
        const reader = new FileReader();
        reader.onload = (e) => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement('canvas');
            const scale = maxWidth / img.width;
            canvas.width = maxWidth;
            canvas.height = img.height * scale;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            resolve(canvas.toDataURL('image/jpeg', 0.75));
          };
          img.src = e.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    async function addGoods() {
      const groupInput = document.getElementById('goodsGroup');
      const oshiInput = document.getElementById('goodsOshi');
      const oshiColorInput = document.getElementById('goodsOshiColor');
      const seriesInput = document.getElementById('goodsSeries');
      const categoryInput = document.getElementById('goodsCategory');
      const nameInput = document.getElementById('goodsName');
      const statusInput = document.getElementById('goodsStatus');
      const countInput = document.getElementById('goodsCount');
      const imageInput = document.getElementById('goodsImage');

      const name = nameInput.value.trim();
      if (!name) {
        alert('グッズ詳細名を入力してください！');
        return;
      }

      const groupName = groupInput.value.trim() || (currentGroup !== 'all' ? currentGroup : 'グループ未設定');
      const oshiName = oshiInput.value.trim() || 'グループ全体';
      const oshiColor = oshiColorInput.value;
      const seriesName = seriesInput.value.trim() || 'シリーズ未設定';
      const categoryName = categoryInput.value.trim() || 'その他';
      const imageData = await resizeImage(imageInput.files[0], 400);
      let count = parseInt(countInput.value) || 0;
      if (statusInput.value === 'owned' && count === 0) {
        count = 1;
      }

      if (groupName !== 'グループ未設定' && !savedGroups.includes(groupName)) {
        savedGroups.push(groupName);
        localStorage.setItem('oshiGroups', JSON.stringify(savedGroups));
      }

      if (oshiName !== 'グループ全体') {
        const existingIdx = savedMembers.findIndex(m => m.group === groupName && m.name === oshiName);
        if (existingIdx >= 0) {
          savedMembers[existingIdx].color = oshiColor;
        } else {
          savedMembers.push({ group: groupName, name: oshiName, color: oshiColor });
        }
        localStorage.setItem('oshiMembers', JSON.stringify(savedMembers));
      }

      const newItem = {
        id: Date.now(),
        group: groupName,
        oshi: oshiName,
        series: seriesName,
        category: categoryName,
        name: name,
        status: statusInput.value,
        count: count,
        image: imageData
      };

      goodsList.unshift(newItem);
      saveAndRender();

      nameInput.value = '';
      statusInput.value = 'unowned';
      countInput.value = '0';
      imageInput.value = '';
    }

    function updateStatus(id, newStatus) {
      const item = goodsList.find(g => g.id === id);
      if (item) {
        item.status = newStatus;
        if (newStatus === 'owned' && item.count === 0) {
          item.count = 1;
        }
        saveAndRender();
      }
    }

    function changeCount(id, delta) {
      const item = goodsList.find(g => g.id === id);
      if (item) {
        item.count = Math.max(0, item.count + delta);
        if (item.count > 0 && item.status === 'unowned') {
          item.status = 'owned';
        }
        saveAndRender();
      }
    }

    function deleteGoods(id) {
      if (confirm('このグッズをリストから削除しますか？')) {
        goodsList = goodsList.filter(g => g.id !== id);
        saveAndRender();
      }
    }

    function setOshiFilter(val) {
      currentOshiFilter = val;
      if (val !== 'all') {
        const color = getMemberColor(val, currentGroup);
        if (color) {
          changeTheme(color);
          document.getElementById('goodsOshi').value = val;
          document.getElementById('goodsOshiColor').value = color;
        }
      }
      renderAll();
    }

    function setSeriesFilter(val) {
      currentSeriesFilter = val;
      renderAll();
    }

    function setCategoryFilter(val) {
      currentCategoryFilter = val;
      renderAll();
    }

    function setStatusFilter(filter, btn) {
      currentStatusFilter = filter;
      btn.parentElement.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      renderAll();
    }

    function jumpToOshiGoods(oshiName) {
      currentOshiFilter = oshiName;
      currentSeriesFilter = 'all';
      currentCategoryFilter = 'all';

      const color = getMemberColor(oshiName, currentGroup);
      if (color) {
        changeTheme(color);
        document.getElementById('goodsOshiColor').value = color;
      }
      document.getElementById('goodsOshi').value = oshiName;

      switchTab('goods');
    }

    // ==================== 設定（マイページ）操作 ====================
    async function updateUserAvatar(input) {
      if (input.files && input.files[0]) {
        const dataUrl = await resizeImage(input.files[0], 200);
        userProfile.avatar = dataUrl;
        localStorage.setItem('oshiUserProfile', JSON.stringify(userProfile));
        renderAll();
      }
    }

    function saveUserProfile() {
      userProfile.name = document.getElementById('settingsUserName').value.trim();
      userProfile.age = document.getElementById('settingsUserAge').value.trim();
      userProfile.bio = document.getElementById('settingsUserBio').value.trim();
      localStorage.setItem('oshiUserProfile', JSON.stringify(userProfile));
      alert('プロフィールを保存しました！');
      renderAll();
    }

    function deleteGroup(groupName) {
      if (confirm(`グループ「${groupName}」を削除しますか？\n※登録済みのグッズ自体は消えませんが、グループ選択リストから外れます。`)) {
        savedGroups = savedGroups.filter(g => g !== groupName);
        savedMembers = savedMembers.filter(m => m.group !== groupName);
        localStorage.setItem('oshiGroups', JSON.stringify(savedGroups));
        localStorage.setItem('oshiMembers', JSON.stringify(savedMembers));
        if (currentGroup === groupName) {
          currentGroup = 'all';
          localStorage.setItem('currentOshiGroup', 'all');
        }
        renderAll();
      }
    }

    function deleteMember(groupName, memberName) {
      if (confirm(`メンバー「${memberName}」をリストから削除しますか？`)) {
        savedMembers = savedMembers.filter(m => !(m.group === groupName && m.name === memberName));
        localStorage.setItem('oshiMembers', JSON.stringify(savedMembers));
        renderAll();
      }
    }

    function resetAllData() {
      if (confirm('本当にすべてのデータ（プロフィール・グループ・メンバー・グッズ一覧）を消去して初期化しますか？')) {
        localStorage.clear();
        location.reload();
      }
    }

    function saveAndRender() {
      localStorage.setItem('oshiGoodsList', JSON.stringify(goodsList));
      renderAll();
    }

    // ==================== 全体描画 ====================
    function renderAll() {
      updateGroupDropdown();

      const groupScopedList = goodsList.filter(item => {
        if (currentGroup === 'all') return true;
        return (item.group || 'グループ未設定') === currentGroup;
      });

      renderHomeView(groupScopedList);
      renderOshiView(groupScopedList);
      renderGoodsView(groupScopedList);
      renderSettingsView();
    }

    // 1. 記録（ホーム）画面
    function renderHomeView(list) {
      const displayName = userProfile.name || 'ゲスト';
      const ageText = userProfile.age ? `（${userProfile.age}歳）` : '';
      document.getElementById('homeUserGreeting').textContent = `${displayName}${ageText} の推し活手帳`;
      document.getElementById('homeUserBio').textContent = userProfile.bio || 'タップしてプロフィールや一言メモを設定';

      const avatarEl = document.getElementById('homeUserAvatar');
      if (userProfile.avatar) {
        avatarEl.innerHTML = `<img src="${userProfile.avatar}" style="width:100%;height:100%;border-radius:50%;object-fit:cover;">`;
      } else {
        avatarEl.textContent = '👤';
      }

      const groupTitle = currentGroup === 'all' ? '全体' : currentGroup;
      document.getElementById('homeHeading').textContent = `📊 推し活の記録（${groupTitle}）`;

      const totalTypes = list.length;
      const ownedTypes = list.filter(g => g.status === 'owned' || g.count > 0).length;
      const totalCount = list.reduce((sum, g) => sum + (g.count || 0), 0);
      const percent = totalTypes === 0 ? 0 : Math.round((ownedTypes / totalTypes) * 100);

      document.getElementById('statTotalTypes').textContent = `${totalTypes}種`;
      document.getElementById('statOwnedTypes').textContent = `${ownedTypes}種`;
      document.getElementById('statTotalCount').textContent = `${totalCount}個`;

      document.getElementById('homeProgressText').textContent = `${ownedTypes} / ${totalTypes} 種 (${percent}%)`;
      document.getElementById('homeProgressBar').style.width = `${percent}%`;

      const summaryContainer = document.getElementById('seriesSummaryList');
      const seriesNames = [...new Set(list.map(g => g.series || 'シリーズ未設定'))];

      if (seriesNames.length === 0) {
        summaryContainer.innerHTML = '<div style="color: var(--text-sub); font-size: 0.85rem;">まだデータがありません。下の「グッズ一覧」から登録してみましょう！</div>';
        return;
      }

      summaryContainer.innerHTML = seriesNames.map(series => {
        const items = list.filter(g => (g.series || 'シリーズ未設定') === series);
        const owned = items.filter(g => g.status === 'owned' || g.count > 0).length;
        const pct = Math.round((owned / items.length) * 100);
        return `
          <div class="series-summary-item">
            <div class="series-summary-top">
              <strong>${escapeHtml(series)}</strong>
              <span style="color: var(--oshi-color); font-weight: bold;">${owned} / ${items.length} 種 (${pct}%)</span>
            </div>
            <div class="progress-bar-bg" style="height: 8px;">
              <div class="progress-bar-fill" style="width: ${pct}%;"></div>
            </div>
          </div>
        `;
      }).join('');
    }

    // 2. 推し一覧画面
    function renderOshiView(list) {
      const groupTitle = currentGroup === 'all' ? '全グループ' : currentGroup;
      document.getElementById('oshiHeading').textContent = `💖 推し一覧（${groupTitle}）`;

      const grid = document.getElementById('oshiListGrid');

      const preRegistered = savedMembers
        .filter(m => currentGroup === 'all' || m.group === currentGroup)
        .map(m => m.name);
      const fromGoods = list.map(g => g.oshi).filter(o => o && o !== 'グループ全体');
      const uniqueOshis = [...new Set([...preRegistered, ...fromGoods])];

      if (uniqueOshis.length === 0) {
        grid.innerHTML = '<div class="empty-msg">個別メンバーはまだ登録されていません。<br>上の入力欄からメンバー名とメンカラを追加するか、「グッズ一覧」からそのまま登録できます！</div>';
        return;
      }

      grid.innerHTML = uniqueOshis.map(oshi => {
        const items = list.filter(g => g.oshi === oshi);
        const owned = items.filter(g => g.status === 'owned' || g.count > 0).length;
        const totalQty = items.reduce((sum, g) => sum + (g.count || 0), 0);
        const pct = items.length === 0 ? 0 : Math.round((owned / items.length) * 100);

        const memberGroups = savedMembers.filter(m => m.name === oshi).map(m => m.group);
        const goodsGroups = items.map(g => g.group).filter(Boolean);
        const groups = [...new Set([...memberGroups, ...goodsGroups])].join(' / ') || groupTitle;

        const mColor = getMemberColor(oshi, currentGroup) || 'var(--oshi-color)';

        return `
          <div class="oshi-profile-card" style="border-top-color: ${mColor};" onclick="jumpToOshiGoods('${escapeHtml(oshi)}')">
            <div class="oshi-card-top">
              <span class="oshi-card-group">${escapeHtml(groups)}</span>
              <span class="menkara-dot" style="background-color: ${mColor};" title="メンカラ"></span>
            </div>
            <div class="oshi-card-name">✨ ${escapeHtml(oshi)}</div>
            <div class="oshi-card-meta">
              <span>所持: ${owned}/${items.length}種 (計${totalQty}個)</span>
              <strong style="color: ${mColor};">${pct}%</strong>
            </div>
            <div class="progress-bar-bg" style="height: 8px;">
              <div class="progress-bar-fill" style="width: ${pct}%; background-color: ${mColor};"></div>
            </div>
          </div>
        `;
      }).join('');
    }

    // 3. グッズ一覧画面
    function renderGoodsView(list) {
      const preRegistered = savedMembers
        .filter(m => currentGroup === 'all' || m.group === currentGroup)
        .map(m => m.name);
      const fromGoods = list.map(g => g.oshi || 'グループ全体');
      const uniqueOshis = [...new Set([...preRegistered, ...fromGoods])];

      const allOshis = [...new Set([...savedMembers.map(m => m.name), ...goodsList.map(g => g.oshi).filter(Boolean)])];
      document.getElementById('oshiSuggestions').innerHTML = allOshis.map(o => `<option value="${escapeHtml(o)}">`).join('');

      if (currentOshiFilter !== 'all' && !uniqueOshis.includes(currentOshiFilter)) currentOshiFilter = 'all';

      document.getElementById('oshiFilterRow').innerHTML = `<span class="filter-label">推し別:</span>` +
        `<button class="filter-btn ${currentOshiFilter === 'all' ? 'active' : ''}" onclick="setOshiFilter('all')">全員</button>` +
        uniqueOshis.map(o => {
          const mColor = getMemberColor(o, currentGroup);
          const dotHtml = mColor ? `<span style="width:9px;height:9px;border-radius:50%;background:${mColor};border:1px solid rgba(255,255,255,0.8);display:inline-block;"></span>` : '';
          return `<button class="filter-btn ${currentOshiFilter === o ? 'active' : ''}" onclick="setOshiFilter('${escapeHtml(o)}')">${dotHtml}${escapeHtml(o)}</button>`;
        }).join('');

      const oshiScoped = list.filter(g => currentOshiFilter === 'all' || (g.oshi || 'グループ全体') === currentOshiFilter);
      const uniqueSeries = [...new Set(oshiScoped.map(g => g.series || 'シリーズ未設定'))];
      const allSeries = [...new Set(goodsList.map(g => g.series).filter(Boolean))];
      document.getElementById('seriesSuggestions').innerHTML = allSeries.map(s => `<option value="${escapeHtml(s)}">`).join('');
      if (currentSeriesFilter !== 'all' && !uniqueSeries.includes(currentSeriesFilter)) currentSeriesFilter = 'all';

      document.getElementById('seriesFilterRow').innerHTML = `<span class="filter-label">ツアー別:</span>` +
        `<button class="filter-btn ${currentSeriesFilter === 'all' ? 'active' : ''}" onclick="setSeriesFilter('all')">すべて</button>` +
        uniqueSeries.map(s => `<button class="filter-btn ${currentSeriesFilter === s ? 'active' : ''}" onclick="setSeriesFilter('${escapeHtml(s)}')">${escapeHtml(s)}</button>`).join('');

      const seriesScoped = oshiScoped.filter(g => currentSeriesFilter === 'all' || (g.series || 'シリーズ未設定') === currentSeriesFilter);
      const uniqueCategories = [...new Set(seriesScoped.map(g => g.category || 'その他'))];
      if (currentCategoryFilter !== 'all' && !uniqueCategories.includes(currentCategoryFilter)) currentCategoryFilter = 'all';

      document.getElementById('categoryFilterRow').innerHTML = `<span class="filter-label">種類別:</span>` +
        `<button class="filter-btn ${currentCategoryFilter === 'all' ? 'active' : ''}" onclick="setCategoryFilter('all')">すべて</button>` +
        uniqueCategories.map(c => `<button class="filter-btn ${currentCategoryFilter === c ? 'active' : ''}" onclick="setCategoryFilter('${escapeHtml(c)}')">${escapeHtml(c)}</button>`).join('');

      const finalFiltered = seriesScoped.filter(item => {
        const matchCat = currentCategoryFilter === 'all' || (item.category || 'その他') === currentCategoryFilter;
        const matchStatus = currentStatusFilter === 'all' || item.status === currentStatusFilter;
        return matchCat && matchStatus;
      });

      const grid = document.getElementById('goodsGrid');
      if (finalFiltered.length === 0) {
        grid.innerHTML = '<div class="empty-msg">該当するグッズがありません。上のフォームから追加してみましょう！</div>';
        return;
      }

      grid.innerHTML = finalFiltered.map(item => {
        const isOwned = item.status === 'owned' || item.count > 0;
        const imgHtml = item.image
          ? `<img src="${item.image}" class="goods-img" alt="${escapeHtml(item.name)}">`
          : `<div class="goods-img">No Image</div>`;

        const mColor = getMemberColor(item.oshi, item.group) || 'var(--oshi-color)';
        const borderStyle = isOwned ? `style="border-color: ${mColor};"` : '';

        return `
          <div class="goods-card ${isOwned ? 'owned' : ''}" ${borderStyle}>
            ${imgHtml}
            <div class="goods-body">
              <div>
                <div class="badge-row">
                  ${currentGroup === 'all' && item.group ? `<span class="group-badge">${escapeHtml(item.group)}</span>` : ''}
                  <span class="oshi-badge" style="background-color: ${mColor};">${escapeHtml(item.oshi || 'グループ全体')}</span>
                  <span class="category-badge">${escapeHtml(item.category || 'その他')}</span>
                </div>
                <div class="goods-series">${escapeHtml(item.series || 'シリーズ未設定')}</div>
                <div class="goods-name">${escapeHtml(item.name)}</div>
              </div>
              <div>
                <div class="status-row">
                  <select class="status-select" onchange="updateStatus(${item.id}, this.value)">
                    <option value="unowned" ${item.status === 'unowned' ? 'selected' : ''}>未所持</option>
                    <option value="owned" ${item.status === 'owned' ? 'selected' : ''}>所持済み</option>
                    <option value="trade" ${item.status === 'trade' ? 'selected' : ''}>交換求</option>
                    <option value="give" ${item.status === 'give' ? 'selected' : ''}>譲渡・出可</option>
                  </select>
                  <div class="count-box">
                    <button class="count-btn" onclick="changeCount(${item.id}, -1)">-</button>
                    <span class="count-num">${item.count}</span>
                    <button class="count-btn" onclick="changeCount(${item.id}, 1)">+</button>
                  </div>
                </div>
                <div class="card-footer">
                  <button class="btn-delete" onclick="deleteGoods(${item.id})">🗑 削除</button>
                </div>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    // 4. 設定（マイページ）画面
    function renderSettingsView() {
      document.getElementById('settingsUserName').value = userProfile.name || '';
      document.getElementById('settingsUserAge').value = userProfile.age || '';
      document.getElementById('settingsUserBio').value = userProfile.bio || '';

      const previewEl = document.getElementById('settingsAvatarPreview');
      if (userProfile.avatar) {
        previewEl.innerHTML = `<img src="${userProfile.avatar}" style="width:100%;height:100%;border-radius:50%;object-fit:cover;">`;
      } else {
        previewEl.textContent = '👤';
      }

      const manageEl = document.getElementById('settingsManageList');
      if (savedGroups.length === 0 && savedMembers.length === 0) {
        manageEl.innerHTML = '<div style="color: var(--text-sub);">登録されているグループやメンバーはありません。</div>';
        return;
      }

      let html = '';
      savedGroups.forEach(g => {
        const members = savedMembers.filter(m => m.group === g);
        const memberBadges = members.map(m => `
          <span style="display:inline-flex;align-items:center;gap:4px;background:#f4f6f9;padding:3px 8px;border-radius:12px;font-size:0.78rem;margin:3px 4px 0 0;">
            <span style="width:9px;height:9px;border-radius:50%;background:${m.color || '#ff4d8d'};display:inline-block;"></span>
            ${escapeHtml(m.name)}
            <button onclick="deleteMember('${escapeHtml(g)}', '${escapeHtml(m.name)}')" style="border:none;background:none;color:#999;cursor:pointer;font-weight:bold;">×</button>
          </span>
        `).join('');

        html += `
          <div class="manage-list-item" style="flex-direction: column; align-items: stretch; gap: 6px;">
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <strong>✨ ${escapeHtml(g)}</strong>
              <button class="btn-delete" onclick="deleteGroup('${escapeHtml(g)}')">グループ削除</button>
            </div>
            <div>${memberBadges || '<span style="font-size:0.78rem;color:#999;">個別メンバーなし（グループ全体管理）</span>'}</div>
          </div>
        `;
      });
      manageEl.innerHTML = html;
    }

    function escapeHtml(str) {
      if (!str) return '';
      return str.replace(/[&<>"']/g, (m) => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    // 初回描画
    renderAll();
  </script>
</body>
</html>