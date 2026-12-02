<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>美甲沙龍・業績手札</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;600;700&display=swap" rel="stylesheet">
  <!-- Firebase v10 Compat SDK（確保所有按鈕與全域事件穩定運作） -->
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans TC', 'sans-serif'],
          },
          colors: {
            tea: {
              bg: '#F6F1EB',        // 柔和燕麥奶茶底色
              card: '#FFFFFF',      // 卡片純白
              soft: '#EFE8DF',      // 淺奶茶按鈕底
              border: '#E5DDD3',    // 細緻暖灰邊框
              primary: '#8C735B',   // 主色烤奶茶棕
              primaryDark: '#735D48',
              accent: '#B59B82',    // 輔色淺摩卡
              text: '#4A3F35',      // 深棕主文字
              muted: '#8E8277',     // 灰棕副文字
              badge: '#F3ECE4',     // 標籤底色
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #F6F1EB;
      color: #4A3F35;
      -webkit-tap-highlight-color: transparent;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }
    /* 隱藏原生 month/date 過寬樣式並保持奶茶質感 */
    input[type="month"], input[type="date"] {
      color-scheme: light;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased">

  <!-- 頂部導覽與員工切換列 -->
  <header class="sticky top-0 z-30 bg-[#F6F1EB]/95 backdrop-blur-md border-b border-tea-border">
    <div class="max-w-3xl mx-auto px-4 pt-3 pb-2.5">
      <!-- 第一列：Logo標題 + 月份選擇 + 唯讀切換 + 匯出 -->
      <div class="flex items-center justify-between gap-2 mb-3">
        <!-- 左側品牌標題與同步狀態 -->
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-10 h-10 rounded-full bg-[#A89078] text-white flex items-center justify-center shrink-0 shadow-xs">
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 3l1.9 5.8a2 2 0 0 0 1.3 1.3L21 12l-5.8 1.9a2 2 0 0 0-1.3 1.3L12 21l-1.9-5.8a2 2 0 0 0-1.3-1.3L3 12l5.8-1.9a2 2 0 0 0 1.3-1.3Z"/>
            </svg>
          </div>
          <div class="truncate">
            <h1 class="text-base sm:text-lg font-bold text-tea-text tracking-tight leading-tight truncate">
              美甲沙龍・業績手札
            </h1>
            <p id="syncStatusLabel" class="text-[11px] sm:text-xs text-tea-muted flex items-center gap-1.5 mt-0.5">
              <span id="syncDot" class="inline-block w-2 h-2 rounded-full bg-amber-400"></span>
              <span id="syncText">正在連線雲端資料庫...</span>
            </p>
          </div>
        </div>

        <!-- 右側工具按鈕組 -->
        <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
          <!-- 唯讀 / 編輯切換鈕 -->
          <button
            type="button"
            id="readonlyToggleBtn"
            onclick="toggleReadOnly()"
            class="flex items-center gap-1 bg-white hover:bg-tea-soft active:scale-95 text-tea-text border border-tea-border rounded-2xl px-2.5 py-2 text-xs font-semibold shadow-2xs transition"
            title="切換編輯或唯讀檢視模式"
          >
            <span id="readonlyIcon">✏️</span>
            <span id="readonlyLabel" class="hidden sm:inline">編輯中</span>
          </button>

          <!-- 月份選擇器 -->
          <label class="flex items-center gap-1 bg-white border border-tea-border rounded-2xl px-2.5 py-1.5 shadow-2xs cursor-pointer">
            <svg class="w-3.5 h-3.5 text-tea-primary shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
              <line x1="16" y1="2" x2="16" y2="6"></line>
              <line x1="8" y1="2" x2="8" y2="6"></line>
              <line x1="3" y1="10" x2="21" y2="10"></line>
            </svg>
            <input
              type="month"
              id="monthPicker"
              onchange="handleMonthChange(this.value)"
              class="text-xs sm:text-sm font-semibold text-tea-text bg-transparent focus:outline-none w-[108px] sm:w-[122px] cursor-pointer"
            />
          </label>

          <!-- 匯出 CSV 按鈕 -->
          <button
            type="button"
            onclick="exportCSV()"
            title="匯出當月 CSV 報表"
            class="w-9 h-9 rounded-2xl bg-white hover:bg-tea-soft active:scale-95 border border-tea-border flex items-center justify-center text-tea-text shadow-2xs transition"
          >
            <svg class="w-4 h-4 text-tea-primary" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
              <polyline points="7 10 12 15 17 10"/>
              <line x1="12" y1="15" x2="12" y2="3"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- 第二列：4 位員工分頁切換 -->
      <div class="grid grid-cols-4 gap-2">
        <button type="button" onclick="selectStaff('魚栗')" data-staff="魚栗" class="staff-tab py-2.5 rounded-2xl text-sm font-bold transition shadow-2xs">魚栗</button>
        <button type="button" onclick="selectStaff('Anna')" data-staff="Anna" class="staff-tab py-2.5 rounded-2xl text-sm font-bold transition shadow-2xs">Anna</button>
        <button type="button" onclick="selectStaff('邱邱')" data-staff="邱邱" class="staff-tab py-2.5 rounded-2xl text-sm font-bold transition shadow-2xs">邱邱</button>
        <button type="button" onclick="selectStaff('貝拉')" data-staff="貝拉" class="staff-tab py-2.5 rounded-2xl text-sm font-bold transition shadow-2xs">貝拉</button>
      </div>
    </div>
  </header>

  <!-- 主內容區塊 -->
  <main class="flex-1 max-w-3xl w-full mx-auto px-4 pt-4 pb-28 space-y-4">

    <!-- 3張頂部即時統計卡片（對應原版設計） -->
    <section class="grid grid-cols-3 gap-2.5 sm:gap-3.5">
      <!-- 卡片 1：目前業績金額 -->
      <div class="bg-white rounded-3xl p-3.5 sm:p-4 border border-tea-border shadow-2xs flex flex-col justify-between">
        <span class="text-xs font-medium text-tea-muted">目前業績金額</span>
        <div class="my-1.5 text-xl sm:text-2xl font-bold text-tea-text tracking-tight">
          <span class="text-xs font-normal text-tea-muted mr-0.5">$</span><span id="statOriginal">0</span>
        </div>
        <span class="text-[11px] text-tea-muted">原價累計</span>
      </div>

      <!-- 卡片 2：目前實收金額（深烤奶茶高亮卡片） -->
      <div class="bg-tea-primary text-white rounded-3xl p-3.5 sm:p-4 shadow-sm flex flex-col justify-between">
        <span class="text-xs font-medium text-white/90">目前實收金額</span>
        <div class="my-1.5 text-xl sm:text-2xl font-bold tracking-tight">
          <span class="text-xs font-normal text-white/80 mr-0.5">$</span><span id="statActual">0</span>
        </div>
        <span class="text-[11px] text-white/85">實際入帳</span>
      </div>

      <!-- 卡片 3：目前累積客數 -->
      <div class="bg-white rounded-3xl p-3.5 sm:p-4 border border-tea-border shadow-2xs flex flex-col justify-between">
        <span class="text-xs font-medium text-tea-muted">目前累積客數</span>
        <div class="my-1.5 text-xl sm:text-2xl font-bold text-tea-text tracking-tight">
          <span id="statCount">0</span><span class="text-xs font-normal text-tea-muted ml-1">位</span>
        </div>
        <span class="text-[11px] text-tea-muted truncate"><span id="statStaffName">魚栗</span>・本月服務</span>
      </div>
    </section>

    <!-- 唯讀模式提示條（僅唯讀時顯示） -->
    <div id="readonlyBanner" class="hidden bg-white border border-tea-accent rounded-3xl p-4 flex items-center justify-between gap-3 shadow-2xs">
      <div class="flex items-center gap-2.5 text-xs sm:text-sm text-tea-text">
        <span class="text-base">🔒</span>
        <div>
          <p class="font-bold">目前為「唯讀檢視模式」</p>
          <p class="text-xs text-tea-muted">可自由切換員工與月份查看即時業績，防止手機誤觸修改。</p>
        </div>
      </div>
      <button type="button" onclick="toggleReadOnly()" class="px-3.5 py-2 rounded-2xl bg-tea-primary text-white text-xs font-bold shrink-0">
        解鎖記帳
      </button>
    </div>

    <!-- 新增 / 編輯業績表單卡片 -->
    <section id="formCard" class="bg-white rounded-3xl border border-tea-border shadow-2xs overflow-hidden">
      <!-- 表單標頭 -->
      <div class="px-5 py-3.5 bg-[#FAF7F2] border-b border-tea-border flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="w-1.5 h-5 rounded-full bg-tea-primary"></span>
          <h2 id="formHeading" class="font-bold text-sm sm:text-base text-tea-text">新增「魚栗」的業績紀錄</h2>
        </div>
        <button
          type="button"
          onclick="resetForm()"
          class="text-xs font-medium text-tea-muted hover:text-tea-text flex items-center gap-1 px-2.5 py-1.5 rounded-xl hover:bg-tea-soft transition"
        >
          <span>↺</span>
          <span>清空重填</span>
        </button>
      </div>

      <form id="recordForm" onsubmit="submitRecord(event)" class="p-4 sm:p-5 space-y-5">
        <input type="hidden" id="editingId" value="" />

        <!-- 服務日期 -->
        <div>
          <label class="block text-xs font-semibold text-tea-muted mb-1.5">服務日期</label>
          <input
            type="date"
            id="serviceDate"
            required
            class="w-full bg-[#FAF7F2] border border-tea-border rounded-2xl px-4 py-3 text-sm font-semibold text-tea-text text-center focus:outline-none focus:border-tea-primary focus:bg-white transition"
          />
        </div>

        <!-- 施作部位切換 -->
        <div>
          <label class="block text-xs font-semibold text-tea-muted mb-1.5">施作部位（切換自動更新單價）</label>
          <div class="grid grid-cols-2 gap-2 p-1.5 bg-tea-soft rounded-2xl border border-tea-border/70">
            <button
              type="button"
              id="btnPartHand"
              onclick="selectPart('手')"
              class="py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 bg-tea-primary text-white shadow-2xs"
            >
              <span>✋</span>
              <span>手部服務</span>
            </button>
            <button
              type="button"
              id="btnPartFoot"
              onclick="selectPart('足')"
              class="py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 text-tea-muted hover:text-tea-text"
            >
              <span>🦶</span>
              <span>足部服務</span>
            </button>
          </div>
        </div>

        <!-- 點選服務項目容器 -->
        <div class="bg-[#FAF7F2] border border-tea-border/80 rounded-2xl p-4 space-y-4">
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs sm:text-sm font-bold text-tea-text">✨ 點選服務項目（自動計算原價）</span>
            <span id="priceModeBadge" class="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-tea-badge text-tea-primary shrink-0">
              目前顯示：手部價格
            </span>
          </div>

          <!-- 1. 主要款式 -->
          <div>
            <div class="text-xs font-semibold text-tea-muted mb-2">主要款式</div>
            <div id="styleButtonsGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
              <!-- JS 動態生成 -->
            </div>

            <!-- 造型自訂金額輸入框 -->
            <div id="customStyleWrapper" class="hidden mt-2.5 p-3 bg-white rounded-2xl border border-tea-primary/40 flex items-center justify-between gap-3">
              <span class="text-xs font-bold text-tea-text">造型自訂原價：</span>
              <div class="flex items-center gap-1">
                <span class="text-sm font-bold text-tea-muted">$</span>
                <input
                  type="number"
                  id="customStyleAmount"
                  min="0"
                  placeholder="輸入金額"
                  oninput="recalculateAll()"
                  class="w-28 bg-[#FAF7F2] border border-tea-border rounded-xl px-3 py-1.5 text-sm font-bold text-right text-tea-text focus:outline-none focus:border-tea-primary"
                />
              </div>
            </div>
          </div>

          <!-- 2. 色彩與底色加購 -->
          <div>
            <div class="text-xs font-semibold text-tea-muted mb-2">色彩與底色加購（可複選）</div>
            <div class="grid grid-cols-2 gap-2.5">
              <!-- 跳色 +50/色 -->
              <div class="bg-white border border-tea-border rounded-2xl p-3 flex flex-col justify-between">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-xs font-bold text-tea-text">跳色</span>
                  <span class="text-[11px] font-semibold text-tea-primary">+$50/色</span>
                </div>
                <div class="flex items-center justify-between bg-[#FAF7F2] rounded-xl p-1">
                  <button type="button" onclick="changeStep('jumpColor', -1)" class="w-8 h-8 rounded-lg bg-white border border-tea-border text-tea-text font-bold active:scale-95">-</button>
                  <span id="stepJumpColor" class="text-xs font-bold text-tea-text">0 色</span>
                  <button type="button" onclick="changeStep('jumpColor', 1)" class="w-8 h-8 rounded-lg bg-tea-primary text-white font-bold active:scale-95">+</button>
                </div>
              </div>

              <!-- 特殊色 +50 -->
              <button type="button" id="btnAddonSpecialColor" onclick="toggleAddon('specialColor')" class="bg-white border border-tea-border rounded-2xl p-3 text-left flex flex-col justify-between transition">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold">特殊色</span>
                  <span class="addon-check w-4 h-4 rounded-full border border-tea-border flex items-center justify-center text-[10px]">✓</span>
                </div>
                <span class="text-xs font-semibold text-tea-primary mt-2">+$50</span>
              </button>

              <!-- 加底色 +100 -->
              <button type="button" id="btnAddonBaseColor" onclick="toggleAddon('baseColor')" class="bg-white border border-tea-border rounded-2xl p-3 text-left flex flex-col justify-between transition">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold">加底色</span>
                  <span class="addon-check w-4 h-4 rounded-full border border-tea-border flex items-center justify-center text-[10px]">✓</span>
                </div>
                <span class="text-xs font-semibold text-tea-primary mt-2">+$100</span>
              </button>

              <!-- 加特殊底色 +150 -->
              <button type="button" id="btnAddonSpecialBase" onclick="toggleAddon('specialBase')" class="bg-white border border-tea-border rounded-2xl p-3 text-left flex flex-col justify-between transition">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold">加特殊底色</span>
                  <span class="addon-check w-4 h-4 rounded-full border border-tea-border flex items-center justify-center text-[10px]">✓</span>
                </div>
                <span class="text-xs font-semibold text-tea-primary mt-2">+$150</span>
              </button>
            </div>
          </div>

          <!-- 3. 卸甲服務 -->
          <div>
            <div class="text-xs font-semibold text-tea-muted mb-2">卸甲服務</div>
            <div id="removalButtonsGrid" class="grid grid-cols-3 gap-2">
              <!-- JS 動態生成 -->
            </div>
          </div>

          <!-- 4. 延甲與纖維補甲 -->
          <div>
            <div class="text-xs font-semibold text-tea-muted mb-2">延甲 / 纖維補甲（按指計價）</div>
            <div id="extensionButtonsGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <!-- JS 動態生成 -->
            </div>
          </div>
        </div>

        <!-- 項目明細文字 -->
        <div>
          <label class="block text-xs font-semibold text-tea-muted mb-1.5">項目明細（自動組裝，亦可手動補充修改）</label>
          <input
            type="text"
            id="itemSummaryInput"
            required
            placeholder="例如：[手] 單色"
            class="w-full bg-[#FAF7F2] border border-tea-border rounded-2xl px-4 py-2.5 text-sm font-medium text-tea-text focus:outline-none focus:border-tea-primary focus:bg-white transition"
          />
        </div>

        <!-- 優惠使用（純標籤紀錄，不自動改動實收金額） -->
        <div>
          <label class="block text-xs font-semibold text-tea-muted mb-2">優惠使用（僅標記紀錄，不自動計算金額）</label>
          <div id="promoButtonsGrid" class="flex flex-wrap gap-2">
            <button type="button" onclick="selectPromo('無優惠')" data-promo="無優惠" class="promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition">無優惠</button>
            <button type="button" onclick="selectPromo('95折')" data-promo="95折" class="promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition">95折</button>
            <button type="button" onclick="selectPromo('壽星折$100')" data-promo="壽星折$100" class="promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition">壽星折$100</button>
            <button type="button" onclick="selectPromo('集點免費卸甲')" data-promo="集點免費卸甲" class="promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition">集點免費卸甲</button>
            <button type="button" onclick="selectPromo('85折')" data-promo="85折" class="promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition">85折</button>
            <button type="button" onclick="selectPromo('其他')" data-promo="其他" class="promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition">其他（手動輸入）</button>
          </div>
          <div id="customPromoWrapper" class="hidden mt-2.5">
            <input
              type="text"
              id="customPromoText"
              placeholder="輸入其他優惠內容或折抵金額（例如：VIP折$200）"
              class="w-full bg-[#FAF7F2] border border-tea-primary/50 rounded-xl px-3.5 py-2 text-xs text-tea-text focus:outline-none focus:bg-white"
            />
          </div>
        </div>

        <!-- 業績金額（原價） & 實收金額 -->
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-tea-muted mb-1.5">業績金額（原價）</label>
            <div class="relative flex items-center">
              <span class="absolute left-3.5 text-sm font-bold text-tea-muted">$</span>
              <input
                type="number"
                id="originalPriceInput"
                min="0"
                required
                value="900"
                class="w-full bg-[#FAF7F2] border border-tea-border rounded-2xl pl-8 pr-3 py-2.5 text-base font-bold text-tea-text focus:outline-none focus:border-tea-primary focus:bg-white transition"
              />
            </div>
          </div>

          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label class="text-xs font-semibold text-tea-primary">實收金額</label>
              <button type="button" onclick="copyOriginalToActual()" class="text-[11px] text-tea-muted underline hover:text-tea-primary">同原價</button>
            </div>
            <div class="relative flex items-center">
              <span class="absolute left-3.5 text-sm font-bold text-tea-primary">$</span>
              <input
                type="number"
                id="actualPriceInput"
                min="0"
                required
                value="900"
                oninput="markActualEdited()"
                class="w-full bg-tea-badge/70 border border-tea-primary/50 rounded-2xl pl-8 pr-3 py-2.5 text-base font-bold text-tea-text focus:outline-none focus:border-tea-primary focus:bg-white transition"
              />
            </div>
          </div>
        </div>

        <!-- 備註欄 -->
        <div>
          <label class="block text-xs font-semibold text-tea-muted mb-1.5">備註欄（客人姓名、付款方式、特別備註）</label>
          <input
            type="text"
            id="noteInput"
            placeholder="例如：林小姐 / 現金 / 新客"
            class="w-full bg-[#FAF7F2] border border-tea-border rounded-2xl px-4 py-2.5 text-sm text-tea-text focus:outline-none focus:border-tea-primary focus:bg-white transition"
          />
        </div>

        <!-- 儲存按鈕列 -->
        <div class="pt-1 flex items-center gap-2.5">
          <button
            type="submit"
            id="submitRecordBtn"
            class="flex-1 bg-tea-primary hover:bg-tea-primaryDark active:scale-[0.99] text-white font-bold py-3.5 px-5 rounded-2xl shadow-sm transition text-sm sm:text-base"
          >
            儲存此筆業績紀錄
          </button>
          <button
            type="button"
            id="cancelEditBtn"
            onclick="resetForm()"
            class="hidden px-4 py-3.5 rounded-2xl bg-tea-soft text-tea-text font-semibold text-sm"
          >
            取消
          </button>
        </div>
      </form>
    </section>

    <!-- 當月業績明細列表 -->
    <section class="bg-white rounded-3xl border border-tea-border shadow-2xs overflow-hidden">
      <div class="px-5 py-3.5 bg-[#FAF7F2] border-b border-tea-border flex items-center justify-between">
        <div class="font-bold text-sm sm:text-base text-tea-text">
          <span id="listTitleStaff" class="text-tea-primary">魚栗</span> 的業績明細
          <span id="listTitleMonth" class="text-xs font-normal text-tea-muted ml-1"></span>
        </div>
        <span id="listRecordCount" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-tea-badge text-tea-text">
          0 筆
        </span>
      </div>

      <div id="recordsListContainer" class="divide-y divide-tea-border">
        <!-- JS 動態渲染明細 -->
      </div>

      <!-- 列表底部加總 -->
      <div class="px-5 py-3.5 bg-tea-soft/70 border-t border-tea-border flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
        <div class="font-semibold text-tea-text">
          累積客數：<span id="footerCount" class="font-bold text-tea-primary">0</span> 位
        </div>
        <div class="flex items-center gap-4">
          <span>業績原價：<strong class="text-tea-text">$<span id="footerOriginal">0</span></strong></span>
          <span>實收總計：<strong class="text-tea-primary text-base">$<span id="footerActual">0</span></strong></span>
        </div>
      </div>
    </section>
  </main>

  <!-- 底部固定懸浮統計列（對應原版設計） -->
  <footer class="fixed bottom-0 inset-x-0 z-20 bg-white/95 backdrop-blur-md border-t border-tea-border shadow-[0_-2px_12px_rgba(74,63,53,0.06)]">
    <div class="max-w-3xl mx-auto px-4 py-2.5 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span id="stickyStaffBadge" class="px-3 py-1 rounded-xl bg-tea-badge text-tea-primary text-xs font-bold">魚栗</span>
        <span class="text-xs text-tea-muted">客數 <strong id="stickyCount" class="text-sm text-tea-text">0</strong></span>
      </div>
      <div class="flex items-center gap-3 sm:gap-5">
        <div class="text-right">
          <span class="text-[11px] text-tea-muted block leading-none">業績原價</span>
          <span class="text-sm font-bold text-tea-text">$<span id="stickyOriginal">0</span></span>
        </div>
        <div class="h-6 w-px bg-tea-border"></div>
        <div class="text-right">
          <span class="text-[11px] text-tea-muted block leading-none">實收總額</span>
          <span class="text-base font-bold text-tea-primary">$<span id="stickyActual">0</span></span>
        </div>
      </div>
    </div>
  </footer>

  <!-- 確認刪除彈窗（不使用原生 confirm） -->
  <div id="deleteConfirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/40 p-4">
    <div class="bg-white rounded-3xl max-w-xs w-full p-5 border border-tea-border shadow-xl space-y-4">
      <h3 class="text-base font-bold text-tea-text">確定刪除此筆業績紀錄？</h3>
      <p id="deleteConfirmText" class="text-xs text-tea-muted leading-relaxed">刪除後將無法復原。</p>
      <div class="flex justify-end gap-2">
        <button type="button" onclick="closeDeleteModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-tea-muted hover:bg-tea-soft">取消</button>
        <button type="button" onclick="confirmDeleteRecord()" class="px-4 py-2 rounded-xl text-xs font-bold bg-rose-500 text-white">確認刪除</button>
      </div>
    </div>
  </div>

  <!-- 輕量提示 Toast -->
  <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-opacity duration-200">
    <div id="toastText" class="bg-tea-text text-white text-xs font-medium px-4 py-2 rounded-2xl shadow-lg">
      已完成操作
    </div>
  </div>

  <script>
    // ==========================================
    // 1. 價目表與應用程式狀態
    // ==========================================
    const LOCAL_STORAGE_KEY = 'moon_nail_salon_records_v1';

    const SERVICE_PRICING = {
      手: {
        styles: [
          { id: 'single', name: '單色', price: 900 },
          { id: 'cateye', name: '貓眼', price: 1000 },
          { id: 'mirror', name: '鏡面', price: 1100 },
          { id: 'french', name: '法式', price: 1200 },
          { id: 'gradient', name: '漸層', price: 1100 },
          { id: 'custom', name: '造型', price: 0, isCustom: true }
        ],
        removal: [
          { id: 'none', name: '無卸甲', price: 0 },
          { id: 'own', name: '本店卸甲', price: 150 },
          { id: 'other', name: '他店卸甲', price: 250 }
        ],
        extensions: [
          { id: 'tipExt', name: '甲片延甲', unit: 100 },
          { id: 'gelExt', name: '凝膠延甲', unit: 130 },
          { id: 'fiberFix', name: '纖維補甲', unit: 50 }
        ]
      },
      足: {
        styles: [
          { id: 'single', name: '單色', price: 1000 },
          { id: 'cateye', name: '貓眼', price: 1200 },
          { id: 'mirror', name: '鏡面', price: 1300 },
          { id: 'french', name: '法式', price: 1400 },
          { id: 'gradient', name: '漸層', price: 1100 },
          { id: 'custom', name: '造型', price: 0, isCustom: true }
        ],
        removal: [
          { id: 'none', name: '無卸甲', price: 0 },
          { id: 'own', name: '本店卸甲', price: 200 },
          { id: 'other', name: '他店卸甲', price: 400 }
        ],
        extensions: [
          { id: 'footExt', name: '足部延甲', unit: 120 },
          { id: 'fiberFix', name: '纖維補甲', unit: 50 }
        ]
      }
    };

    let state = {
      staff: '魚栗',
      month: '',
      part: '手',
      styleId: 'single',
      removalId: 'none',
      addons: {
        jumpColor: 0,
        specialColor: false,
        baseColor: false,
        specialBase: false
      },
      steps: {
        tipExt: 0,
        gelExt: 0,
        footExt: 0,
        fiberFix: 0
      },
      promo: '無優惠',
      actualManuallyEdited: false,
      readOnly: false,
      records: [],
      pendingDeleteId: null
    };

    let firestoreDb = null;
    let isCloudConnected = false;

    // ==========================================
    // 2. 初始化日期與啟動流程
    // ==========================================
    function getTodayISO() {
      const d = new Date();
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    function initApp() {
      const today = getTodayISO();
      state.month = today.slice(0, 7);

      document.getElementById('monthPicker').value = state.month;
      document.getElementById('serviceDate').value = today;

      // 先載入本機快取紀錄確保畫面秒開
      loadLocalRecords();

      // 檢查網址是否帶有 ?readonly=1
      const params = new URLSearchParams(window.location.search);
      if (params.get('readonly') === '1') {
        state.readOnly = true;
      }

      updateStaffTabsUI();
      updateReadOnlyUI();
      renderServiceSelectors();
      selectPromo('無優惠');
      recalculateAll();
      renderRecordsList();

      // 初始化 Firebase Firestore 同步
      initFirebase();
    }

    // ==========================================
    // 3. Firebase 雲端連線與本機雙向備援
    // ==========================================
    function initFirebase() {
      try {
        if (typeof firebase === 'undefined') {
          setSyncStatus('offline', '單機離線模式（本機自動儲存）');
          return;
        }

        const firebaseConfig = {
          apiKey: "AIzaSyBFN8Y0z63Hpt_bLfWVNoujmwHns2XrZEo",
          authDomain: "moon-28376.firebaseapp.com",
          projectId: "moon-28376",
          storageBucket: "moon-28376.firebasestorage.app",
          messagingSenderId: "693105460411",
          appId: "1:693105460411:web:440a1eb9d33b59b827d59e",
          measurementId: "G-0MKP41XSYD"
        };

        if (!firebase.apps.length) {
          firebase.initializeApp(firebaseConfig);
        }
        firestoreDb = firebase.firestore();

        // 監聽 salon_records 集合即時同步
        firestoreDb.collection('salon_records').onSnapshot(
          function(snapshot) {
            isCloudConnected = true;
            setSyncStatus('online', '雲端即時同步已連線');
            const cloudList = [];
            snapshot.forEach(function(doc) {
              cloudList.push(Object.assign({ id: doc.id }, doc.data()));
            });
            state.records = cloudList;
            saveLocalRecords();
            renderRecordsList();
          },
          function(err) {
            console.warn('Firestore 監聽權限或連線提示:', err);
            isCloudConnected = false;
            setSyncStatus('offline', '單機備援模式（請確認 Firestore 規則）');
          }
        );
      } catch (e) {
        console.warn('Firebase 初始化略過:', e);
        isCloudConnected = false;
        setSyncStatus('offline', '單機備援模式（本機自動儲存）');
      }
    }

    function setSyncStatus(mode, text) {
      const dot = document.getElementById('syncDot');
      const label = document.getElementById('syncText');
      label.textContent = text;
      if (mode === 'online') {
        dot.className = 'inline-block w-2 h-2 rounded-full bg-emerald-500';
      } else {
        dot.className = 'inline-block w-2 h-2 rounded-full bg-amber-500';
      }
    }

    function loadLocalRecords() {
      try {
        const raw = localStorage.getItem(LOCAL_STORAGE_KEY);
        if (raw) {
          state.records = JSON.parse(raw) || [];
        }
      } catch (e) {
        state.records = [];
      }
    }

    function saveLocalRecords() {
      try {
        localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(state.records));
      } catch (e) {}
    }

    // ==========================================
    // 4. 員工、月份與唯讀切換
    // ==========================================
    function selectStaff(name) {
      state.staff = name;
      updateStaffTabsUI();
      if (!document.getElementById('editingId').value) {
        document.getElementById('formHeading').textContent = `新增「${name}」的業績紀錄`;
      }
      renderRecordsList();
    }

    function updateStaffTabsUI() {
      document.querySelectorAll('.staff-tab').forEach(btn => {
        const active = btn.dataset.staff === state.staff;
        if (active) {
          btn.className = 'staff-tab py-2.5 rounded-2xl text-sm font-bold transition shadow-xs bg-tea-primary text-white';
        } else {
          btn.className = 'staff-tab py-2.5 rounded-2xl text-sm font-bold transition shadow-2xs bg-white text-tea-muted hover:text-tea-text border border-tea-border/70';
        }
      });

      document.getElementById('statStaffName').textContent = state.staff;
      document.getElementById('listTitleStaff').textContent = state.staff;
      document.getElementById('stickyStaffBadge').textContent = state.staff;
    }

    function handleMonthChange(val) {
      if (!val) return;
      state.month = val;
      renderRecordsList();
    }

    function toggleReadOnly() {
      state.readOnly = !state.readOnly;
      updateReadOnlyUI();
      renderRecordsList();
      showToast(state.readOnly ? '已切換為「唯讀檢視模式」' : '已切換為「編輯記帳模式」');
    }

    function updateReadOnlyUI() {
      const btn = document.getElementById('readonlyToggleBtn');
      const icon = document.getElementById('readonlyIcon');
      const label = document.getElementById('readonlyLabel');
      const banner = document.getElementById('readonlyBanner');
      const formCard = document.getElementById('formCard');

      if (state.readOnly) {
        btn.className = 'flex items-center gap-1 bg-tea-primary text-white border border-tea-primary rounded-2xl px-2.5 py-2 text-xs font-semibold shadow-2xs transition';
        icon.textContent = '🔒';
        label.textContent = '唯讀中';
        banner.classList.remove('hidden');
        formCard.classList.add('hidden');
      } else {
        btn.className = 'flex items-center gap-1 bg-white hover:bg-tea-soft active:scale-95 text-tea-text border border-tea-border rounded-2xl px-2.5 py-2 text-xs font-semibold shadow-2xs transition';
        icon.textContent = '✏️';
        label.textContent = '編輯中';
        banner.classList.add('hidden');
        formCard.classList.remove('hidden');
      }
    }

    // ==========================================
    // 5. 手/足部位切換與服務項目渲染
    // ==========================================
    function selectPart(part) {
      state.part = part;
      // 切換部位時重設延甲指數量，避免手足項目混淆
      state.steps.tipExt = 0;
      state.steps.gelExt = 0;
      state.steps.footExt = 0;

      const handBtn = document.getElementById('btnPartHand');
      const footBtn = document.getElementById('btnPartFoot');

      if (part === '手') {
        handBtn.className = 'py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 bg-tea-primary text-white shadow-2xs';
        footBtn.className = 'py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 text-tea-muted hover:text-tea-text';
      } else {
        footBtn.className = 'py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 bg-tea-primary text-white shadow-2xs';
        handBtn.className = 'py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 text-tea-muted hover:text-tea-text';
      }

      document.getElementById('priceModeBadge').textContent = `目前顯示：${part}部價格`;
      renderServiceSelectors();
      recalculateAll();
    }

    function renderServiceSelectors() {
      const data = SERVICE_PRICING[state.part];

      // 1. 主要款式卡片（2欄大按鈕，還原截圖手感）
      const styleGrid = document.getElementById('styleButtonsGrid');
      styleGrid.innerHTML = data.styles.map(item => {
        const selected = state.styleId === item.id;
        return `
          <button
            type="button"
            onclick="selectStyle('${item.id}')"
            class="p-3.5 rounded-2xl border text-left transition flex flex-col justify-between ${
              selected
                ? 'bg-tea-primary text-white border-tea-primary shadow-xs'
                : 'bg-white text-tea-text border-tea-border hover:border-tea-primary/60'
            }"
          >
            <span class="text-sm font-bold">${item.name}</span>
            <span class="text-xs mt-1 ${selected ? 'text-white/90 font-semibold' : 'text-tea-muted'}">
              ${item.isCustom ? '自訂金額' : '$' + item.price}
            </span>
          </button>
        `;
      }).join('');

      // 造型自訂金額框
      const customWrap = document.getElementById('customStyleWrapper');
      if (state.styleId === 'custom') {
        customWrap.classList.remove('hidden');
      } else {
        customWrap.classList.add('hidden');
      }

      // 2. 卸甲選項
      const removalGrid = document.getElementById('removalButtonsGrid');
      removalGrid.innerHTML = data.removal.map(item => {
        const selected = state.removalId === item.id;
        return `
          <button
            type="button"
            onclick="selectRemoval('${item.id}')"
            class="p-2.5 rounded-2xl border text-center transition flex flex-col items-center justify-center ${
              selected
                ? 'bg-tea-primary text-white border-tea-primary shadow-2xs'
                : 'bg-white text-tea-text border-tea-border hover:border-tea-primary/60'
            }"
          >
            <span class="text-xs font-bold">${item.name}</span>
            <span class="text-[11px] mt-0.5 ${selected ? 'text-white/90' : 'text-tea-muted'}">
              ${item.price === 0 ? '$0' : '+$' + item.price}
            </span>
          </button>
        `;
      }).join('');

      // 3. 延甲與補甲計指器
      const extGrid = document.getElementById('extensionButtonsGrid');
      extGrid.innerHTML = data.extensions.map(ext => {
        const count = state.steps[ext.id] || 0;
        return `
          <div class="bg-white border ${count > 0 ? 'border-tea-primary bg-tea-badge/40' : 'border-tea-border'} rounded-2xl p-2.5 flex items-center justify-between">
            <div>
              <div class="text-xs font-bold text-tea-text">${ext.name}</div>
              <div class="text-[11px] text-tea-primary font-medium">$${ext.unit}/指</div>
            </div>
            <div class="flex items-center gap-1.5 bg-[#FAF7F2] rounded-xl p-1">
              <button type="button" onclick="changeStep('${ext.id}', -1)" class="w-7 h-7 rounded-lg bg-white border border-tea-border text-tea-text font-bold active:scale-95">-</button>
              <span class="text-xs font-bold w-8 text-center">${count}指</span>
              <button type="button" onclick="changeStep('${ext.id}', 1)" class="w-7 h-7 rounded-lg bg-tea-primary text-white font-bold active:scale-95">+</button>
            </div>
          </div>
        `;
      }).join('');

      // 4. 加購狀態更新
      document.getElementById('stepJumpColor').textContent = `${state.addons.jumpColor} 色`;
      updateAddonBtnStyle('btnAddonSpecialColor', state.addons.specialColor);
      updateAddonBtnStyle('btnAddonBaseColor', state.addons.baseColor);
      updateAddonBtnStyle('btnAddonSpecialBase', state.addons.specialBase);
    }

    function updateAddonBtnStyle(btnId, active) {
      const btn = document.getElementById(btnId);
      const icon = btn.querySelector('.addon-check');
      if (active) {
        btn.className = 'bg-tea-badge/70 border border-tea-primary rounded-2xl p-3 text-left flex flex-col justify-between transition';
        icon.className = 'addon-check w-4 h-4 rounded-full bg-tea-primary text-white flex items-center justify-center text-[10px]';
      } else {
        btn.className = 'bg-white border border-tea-border rounded-2xl p-3 text-left flex flex-col justify-between transition';
        icon.className = 'addon-check w-4 h-4 rounded-full border border-tea-border flex items-center justify-center text-[10px] text-transparent';
      }
    }

    function selectStyle(id) {
      state.styleId = id;
      renderServiceSelectors();
      recalculateAll();
      if (id === 'custom') {
        setTimeout(() => document.getElementById('customStyleAmount').focus(), 50);
      }
    }

    function selectRemoval(id) {
      state.removalId = id;
      renderServiceSelectors();
      recalculateAll();
    }

    function toggleAddon(key) {
      state.addons[key] = !state.addons[key];
      renderServiceSelectors();
      recalculateAll();
    }

    function changeStep(key, delta) {
      if (key === 'jumpColor') {
        state.addons.jumpColor = Math.max(0, Math.min(10, state.addons.jumpColor + delta));
      } else {
        state.steps[key] = Math.max(0, Math.min(10, (state.steps[key] || 0) + delta));
      }
      renderServiceSelectors();
      recalculateAll();
    }

    function selectPromo(promoName) {
      state.promo = promoName;
      document.querySelectorAll('.promo-pill').forEach(btn => {
        if (btn.dataset.promo === promoName) {
          btn.className = 'promo-pill px-3.5 py-2 rounded-xl text-xs font-bold border transition bg-tea-primary text-white border-tea-primary';
        } else {
          btn.className = 'promo-pill px-3.5 py-2 rounded-xl text-xs font-semibold border transition bg-white text-tea-text border-tea-border hover:bg-tea-soft';
        }
      });

      const customWrap = document.getElementById('customPromoWrapper');
      if (promoName === '其他') {
        customWrap.classList.remove('hidden');
      } else {
        customWrap.classList.add('hidden');
      }
    }

    function markActualEdited() {
      state.actualManuallyEdited = true;
    }

    function copyOriginalToActual() {
      const orig = document.getElementById('originalPriceInput').value;
      document.getElementById('actualPriceInput').value = orig;
      state.actualManuallyEdited = false;
      showToast('實收金額已同步為原價');
    }

    // ==========================================
    // 6. 自動計算原價與組裝明細文字
    // ==========================================
    function recalculateAll() {
      const data = SERVICE_PRICING[state.part];
      let total = 0;
      const parts = [];

      // 主款式
      const styleObj = data.styles.find(s => s.id === state.styleId);
      if (styleObj) {
        if (styleObj.isCustom) {
          const customAmt = Number(document.getElementById('customStyleAmount').value) || 0;
          total += customAmt;
          parts.push(`造型($${customAmt})`);
        } else {
          total += styleObj.price;
          parts.push(styleObj.name);
        }
      }

      // 加購色
      if (state.addons.jumpColor > 0) {
        total += state.addons.jumpColor * 50;
        parts.push(`跳色(${state.addons.jumpColor}色)`);
      }
      if (state.addons.specialColor) {
        total += 50;
        parts.push('特殊色');
      }
      if (state.addons.baseColor) {
        total += 100;
        parts.push('加底色');
      }
      if (state.addons.specialBase) {
        total += 150;
        parts.push('加特殊底色');
      }

      // 卸甲
      const remObj = data.removal.find(r => r.id === state.removalId);
      if (remObj && remObj.price > 0) {
        total += remObj.price;
        parts.push(remObj.name);
      }

      // 延甲 / 補甲
      data.extensions.forEach(ext => {
        const cnt = state.steps[ext.id] || 0;
        if (cnt > 0) {
          total += cnt * ext.unit;
          parts.push(`${ext.name}×${cnt}指`);
        }
      });

      document.getElementById('originalPriceInput').value = total;
      if (!state.actualManuallyEdited) {
        document.getElementById('actualPriceInput').value = total;
      }

      document.getElementById('itemSummaryInput').value = `[${state.part}] ` + parts.join(' + ');
    }

    // ==========================================
    // 7. 新增、編輯與刪除業績紀錄
    // ==========================================
    function resetForm() {
      document.getElementById('editingId').value = '';
      document.getElementById('formHeading').textContent = `新增「${state.staff}」的業績紀錄`;
      document.getElementById('submitRecordBtn').textContent = '儲存此筆業績紀錄';
      document.getElementById('cancelEditBtn').classList.add('hidden');

      document.getElementById('serviceDate').value = getTodayISO();
      document.getElementById('customStyleAmount').value = '';
      document.getElementById('customPromoText').value = '';
      document.getElementById('noteInput').value = '';

      state.part = '手';
      state.styleId = 'single';
      state.removalId = 'none';
      state.addons = { jumpColor: 0, specialColor: false, baseColor: false, specialBase: false };
      state.steps = { tipExt: 0, gelExt: 0, footExt: 0, fiberFix: 0 };
      state.actualManuallyEdited = false;

      selectPart('手');
      selectPromo('無優惠');
      recalculateAll();
    }

    async function submitRecord(e) {
      e.preventDefault();
      if (state.readOnly) {
        showToast('唯讀模式無法新增紀錄');
        return;
      }

      const dateVal = document.getElementById('serviceDate').value;
      const summaryVal = document.getElementById('itemSummaryInput').value.trim();
      const origVal = Number(document.getElementById('originalPriceInput').value) || 0;
      const actVal = Number(document.getElementById('actualPriceInput').value) || 0;
      const noteVal = document.getElementById('noteInput').value.trim();

      let promoVal = state.promo;
      if (state.promo === '其他') {
        const extra = document.getElementById('customPromoText').value.trim();
        promoVal = extra ? `其他：${extra}` : '其他優惠';
      }

      const editingId = document.getElementById('editingId').value;
      const recordData = {
        staff: state.staff,
        date: dateVal,
        month: dateVal.slice(0, 7),
        part: state.part,
        serviceSummary: summaryVal,
        promo: promoVal,
        originalPrice: origVal,
        actualPrice: actVal,
        note: noteVal,
        updatedAt: Date.now()
      };

      const submitBtn = document.getElementById('submitRecordBtn');
      submitBtn.disabled = true;

      try {
        if (firestoreDb && isCloudConnected) {
          if (editingId) {
            await firestoreDb.collection('salon_records').doc(editingId).update(recordData);
          } else {
            recordData.createdAt = Date.now();
            await firestoreDb.collection('salon_records').add(recordData);
          }
        } else {
          // 單機模式儲存
          if (editingId) {
            const idx = state.records.findIndex(r => r.id === editingId);
            if (idx !== -1) {
              state.records[idx] = Object.assign({}, state.records[idx], recordData);
            }
          } else {
            recordData.id = 'local_' + Date.now();
            recordData.createdAt = Date.now();
            state.records.push(recordData);
          }
          saveLocalRecords();
          renderRecordsList();
        }

        if (recordData.month && recordData.month !== state.month) {
          state.month = recordData.month;
          document.getElementById('monthPicker').value = state.month;
        }

        showToast(editingId ? '已更新業績紀錄' : `已儲存「${state.staff}」的業績紀錄`);
        resetForm();
      } catch (err) {
        console.error('儲存失敗:', err);
        showToast('雲端寫入失敗，請檢查 Firestore 規則設定');
      } finally {
        submitBtn.disabled = false;
      }
    }

    function editRecord(id) {
      if (state.readOnly) return;
      const target = state.records.find(r => r.id === id);
      if (!target) return;

      document.getElementById('editingId').value = target.id;
      document.getElementById('formHeading').textContent = `編輯「${target.staff}」的業績紀錄`;
      document.getElementById('submitRecordBtn').textContent = '確認修改並儲存';
      document.getElementById('cancelEditBtn').classList.remove('hidden');

      document.getElementById('serviceDate').value = target.date;
      if (target.part === '手' || target.part === '足') {
        selectPart(target.part);
      }

      document.getElementById('itemSummaryInput').value = target.serviceSummary;
      document.getElementById('originalPriceInput').value = target.originalPrice;
      document.getElementById('actualPriceInput').value = target.actualPrice;
      document.getElementById('noteInput').value = target.note || '';
      state.actualManuallyEdited = true;

      if (target.promo && target.promo.startsWith('其他：')) {
        selectPromo('其他');
        document.getElementById('customPromoText').value = target.promo.replace('其他：', '');
      } else {
        const standard = ['無優惠', '95折', '壽星折$100', '集點免費卸甲', '85折', '其他'];
        if (standard.includes(target.promo)) {
          selectPromo(target.promo);
        } else {
          selectPromo('其他');
          document.getElementById('customPromoText').value = target.promo || '';
        }
      }

      document.getElementById('formCard').scrollIntoView({ behavior: 'smooth' });
      showToast('已載入紀錄至編輯表單');
    }

    function askDeleteRecord(id) {
      if (state.readOnly) return;
      const target = state.records.find(r => r.id === id);
      if (!target) return;
      state.pendingDeleteId = id;
      document.getElementById('deleteConfirmText').textContent =
        `確定刪除 ${target.date}「${target.serviceSummary}」（實收 $${target.actualPrice}）嗎？`;
      const modal = document.getElementById('deleteConfirmModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDeleteModal() {
      state.pendingDeleteId = null;
      const modal = document.getElementById('deleteConfirmModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    async function confirmDeleteRecord() {
      const id = state.pendingDeleteId;
      closeDeleteModal();
      if (!id) return;

      try {
        if (firestoreDb && isCloudConnected && !id.startsWith('local_')) {
          await firestoreDb.collection('salon_records').doc(id).delete();
        } else {
          state.records = state.records.filter(r => r.id !== id);
          saveLocalRecords();
          renderRecordsList();
        }
        if (document.getElementById('editingId').value === id) {
          resetForm();
        }
        showToast('已刪除該筆紀錄');
      } catch (err) {
        console.error('刪除失敗:', err);
        showToast('刪除失敗，請稍後再試');
      }
    }

    // ==========================================
    // 8. 渲染統計數字與當月明細列表
    // ==========================================
    function renderRecordsList() {
      const list = state.records
        .filter(r => r.staff === state.staff && (r.month === state.month || (r.date && r.date.startsWith(state.month))))
        .sort((a, b) => {
          if (a.date !== b.date) return b.date.localeCompare(a.date);
          return (b.createdAt || 0) - (a.createdAt || 0);
        });

      let totalOrig = 0;
      let totalAct = 0;
      list.forEach(r => {
        totalOrig += Number(r.originalPrice) || 0;
        totalAct += Number(r.actualPrice) || 0;
      });
      const count = list.length;

      // 更新 3 張頂部卡片
      document.getElementById('statOriginal').textContent = totalOrig.toLocaleString();
      document.getElementById('statActual').textContent = totalAct.toLocaleString();
      document.getElementById('statCount').textContent = count;

      // 更新列表標題與加總列
      document.getElementById('listTitleMonth').textContent = `(${state.month})`;
      document.getElementById('listRecordCount').textContent = `${count} 筆`;
      document.getElementById('footerCount').textContent = count;
      document.getElementById('footerOriginal').textContent = totalOrig.toLocaleString();
      document.getElementById('footerActual').textContent = totalAct.toLocaleString();

      // 更新底部懸浮統計列
      document.getElementById('stickyCount').textContent = count;
      document.getElementById('stickyOriginal').textContent = totalOrig.toLocaleString();
      document.getElementById('stickyActual').textContent = totalAct.toLocaleString();

      const container = document.getElementById('recordsListContainer');
      if (count === 0) {
        container.innerHTML = `
          <div class="py-10 px-4 text-center space-y-1.5">
            <p class="text-sm font-bold text-tea-text">「${escapeHtml(state.staff)}」在 ${escapeHtml(state.month)} 尚無紀錄</p>
            <p class="text-xs text-tea-muted">切換上方員工頁籤或月份可查看其他歷史紀錄</p>
          </div>
        `;
        return;
      }

      container.innerHTML = list.map(item => {
        const hasPromo = item.promo && item.promo !== '無優惠';
        const promoTag = hasPromo
          ? `<span class="px-2 py-0.5 rounded-lg text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200">${escapeHtml(item.promo)}</span>`
          : '';

        const noteLine = item.note
          ? `<p class="text-xs text-tea-muted mt-1">備註：${escapeHtml(item.note)}</p>`
          : '';

        const actionBtns = state.readOnly
          ? ''
          : `
            <div class="flex items-center gap-1.5 pl-2 border-l border-tea-border">
              <button type="button" onclick="editRecord('${item.id}')" class="px-2.5 py-1.5 rounded-xl text-xs font-semibold bg-tea-soft text-tea-text hover:bg-tea-border transition">編輯</button>
              <button type="button" onclick="askDeleteRecord('${item.id}')" class="px-2.5 py-1.5 rounded-xl text-xs font-semibold bg-rose-50 text-rose-600 hover:bg-rose-100 transition">刪除</button>
            </div>
          `;

        return `
          <div class="p-4 sm:px-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="space-y-1 min-w-0 flex-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-2.5 py-0.5 rounded-lg bg-tea-badge text-tea-primary text-xs font-bold">${escapeHtml(item.date)}</span>
                ${promoTag}
              </div>
              <div class="text-sm font-bold text-tea-text break-words pt-0.5">${escapeHtml(item.serviceSummary)}</div>
              ${noteLine}
            </div>

            <div class="flex items-center justify-between sm:justify-end gap-3 pt-2 sm:pt-0 border-t sm:border-t-0 border-tea-border/60">
              <div class="flex items-center gap-3.5 text-right">
                <div>
                  <div class="text-[10px] text-tea-muted">業績原價</div>
                  <div class="text-xs sm:text-sm font-bold text-tea-text">$${Number(item.originalPrice).toLocaleString()}</div>
                </div>
                <div>
                  <div class="text-[10px] text-tea-primary font-semibold">實收金額</div>
                  <div class="text-sm sm:text-base font-bold text-tea-primary">$${Number(item.actualPrice).toLocaleString()}</div>
                </div>
              </div>
              ${actionBtns}
            </div>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 9. 匯出 CSV 與輔助工具
    // ==========================================
    function exportCSV() {
      const list = state.records
        .filter(r => r.staff === state.staff && (r.month === state.month || (r.date && r.date.startsWith(state.month))))
        .sort((a, b) => a.date.localeCompare(b.date));

      if (list.length === 0) {
        showToast(`${state.staff} 在 ${state.month} 無紀錄可匯出`);
        return;
      }

      let sumOrig = 0;
      let sumAct = 0;
      const rows = [['員工', '日期', '部位', '服務項目明細', '優惠使用', '業績金額(原價)', '實收金額', '備註']];

      list.forEach(r => {
        const o = Number(r.originalPrice) || 0;
        const a = Number(r.actualPrice) || 0;
        sumOrig += o;
        sumAct += a;
        rows.push([
          r.staff,
          r.date,
          r.part || '',
          `"${(r.serviceSummary || '').replace(/"/g, '""')}"`,
          `"${(r.promo || '無優惠').replace(/"/g, '""')}"`,
          o,
          a,
          `"${(r.note || '').replace(/"/g, '""')}"`
        ]);
      });

      rows.push([]);
      rows.push(['總計', `累積客數：${list.length}位`, '', '', '', sumOrig, sumAct, '']);

      const csv = '\uFEFF' + rows.map(r => r.join(',')).join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `美甲業績_${state.staff}_${state.month}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('已匯出當月 CSV 報表');
    }

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      document.getElementById('toastText').textContent = msg;
      box.classList.remove('opacity-0');
      box.classList.add('opacity-100');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.remove('opacity-100');
        box.classList.add('opacity-0');
      }, 2200);
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
