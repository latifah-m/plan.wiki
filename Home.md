[[text](url)](<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>لوحة متابعة الخطة التشغيلية</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#F7F5EE;
    --surface:#FFFFFF;
    --ink:#1E2A24;
    --ink-soft:#5B6B62;
    --ink-faint:#8A9289;
    --accent:#0E6B4C;
    --accent-soft:#E4F1EA;
    --gold:#B98A2E;
    --gold-soft:#FBF1DD;
    --line:#E4DFD3;
    --line-strong:#D3CCBC;
    --status-none:#9B9184;
    --status-none-bg:#F0EDE6;
    --status-progress:#C08A1E;
    --status-progress-bg:#FCF1DA;
    --status-done:#1F7A4D;
    --status-done-bg:#E3F3E9;
    --status-stuck:#B4432E;
    --status-stuck-bg:#FBE7E2;
    --axis-1:#0E6B4C;
    --axis-2:#2A7D8C;
    --axis-3:#6B4A7D;
    --axis-4:#B98A2E;
    --axis-5:#A24D33;
    --radius:10px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:'Tajawal', sans-serif;
    font-size:15px;
    line-height:1.6;
    min-height:100vh;
  }
  h1,h2,h3,.font-display{font-family:'IBM Plex Sans Arabic', sans-serif;}
  ::selection{background:var(--accent-soft);}

  .wrap{max-width:1180px;margin:0 auto;padding:28px 20px 80px;}

  /* ===== Header ===== */
  .topbar{
    display:flex;justify-content:space-between;align-items:flex-start;
    gap:20px;flex-wrap:wrap;margin-bottom:22px;
  }
  .titleblock .eyebrow{
    color:var(--accent);font-weight:600;font-size:13px;margin-bottom:6px;
  }
  .titleblock h1{
    font-size:26px;font-weight:700;margin:0 0 4px;color:var(--ink);
  }
  .titleblock p{margin:0;color:var(--ink-soft);font-size:14px;}

  .actions{display:flex;gap:8px;flex-wrap:wrap;align-self:flex-start;}
  .btn{
    border:1px solid var(--line-strong);background:var(--surface);
    color:var(--ink);padding:9px 14px;border-radius:8px;font-family:inherit;
    font-size:13.5px;cursor:pointer;display:inline-flex;align-items:center;gap:6px;
    transition:border-color .15s ease, background .15s ease;
  }
  .btn:hover{border-color:var(--accent);}
  .btn.primary{background:var(--accent);color:#fff;border-color:var(--accent);}
  .btn.primary:hover{background:#0b5a3f;}
  .btn.active{background:var(--ink);color:#fff;border-color:var(--ink);}
  .btn:disabled{opacity:.5;cursor:not-allowed;}

  .view-banner{
    display:none;background:var(--gold-soft);border:1px solid var(--gold);
    color:#7A5C1E;padding:10px 14px;border-radius:8px;font-size:13.5px;
    margin-bottom:18px;align-items:center;gap:8px;
  }
  .view-banner.show{display:flex;}

  /* ===== Stats ===== */
  .stats{
    display:grid;grid-template-columns:1.3fr repeat(4,1fr);gap:12px;margin-bottom:22px;
  }
  @media (max-width:900px){.stats{grid-template-columns:repeat(2,1fr);}}
  .stat-card{
    background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);
    padding:16px 18px;
  }
  .ring-card{display:flex;align-items:center;gap:16px;}
  .ring-card .ring-num{font-size:22px;font-weight:700;font-family:'IBM Plex Sans Arabic';}
  .ring-card .ring-label{color:var(--ink-soft);font-size:13px;margin-top:2px;}
  .stat-card .num{font-size:24px;font-weight:700;font-family:'IBM Plex Sans Arabic';}
  .stat-card .label{color:var(--ink-soft);font-size:13px;margin-top:4px;}
  .stat-card.done .num{color:var(--status-done);}
  .stat-card.progress .num{color:var(--status-progress);}
  .stat-card.none .num{color:var(--status-none);}
  .stat-card.stuck .num{color:var(--status-stuck);}

  /* ===== Filters ===== */
  .filters{
    background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);
    padding:14px 16px;margin-bottom:20px;display:flex;gap:12px;flex-wrap:wrap;align-items:center;
  }
  .filters input[type=text]{
    flex:1;min-width:180px;border:1px solid var(--line-strong);border-radius:7px;
    padding:9px 12px;font-family:inherit;font-size:13.5px;background:var(--bg);color:var(--ink);
  }
  .filters select{
    border:1px solid var(--line-strong);border-radius:7px;padding:9px 12px;
    font-family:inherit;font-size:13.5px;background:var(--bg);color:var(--ink);cursor:pointer;
  }
  .filters .count{color:var(--ink-faint);font-size:13px;white-space:nowrap;}

  /* ===== Axis groups ===== */
  .axis-group{
    background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);
    margin-bottom:14px;overflow:hidden;
  }
  .axis-head{
    display:flex;align-items:center;gap:12px;padding:14px 16px;cursor:pointer;
    border-inline-start:4px solid var(--axis-color, var(--accent));
  }
  .axis-head:hover{background:var(--bg);}
  .axis-head .chev{color:var(--ink-faint);font-size:12px;transition:transform .15s ease;flex:0 0 auto;}
  .axis-group.collapsed .chev{transform:rotate(-90deg);}
  .axis-head .axis-name{font-weight:700;font-size:15.5px;font-family:'IBM Plex Sans Arabic';flex:1;}
  .axis-head .axis-strategic{color:var(--ink-soft);font-size:12.5px;display:block;font-weight:400;margin-top:2px;}
  .axis-head .axis-meta{display:flex;align-items:center;gap:14px;flex:0 0 auto;}
  .axis-ring{flex:0 0 auto;display:flex;align-items:center;}
  .axis-ring svg{display:block;}
  .axis-count{font-size:12.5px;color:var(--ink-soft);white-space:nowrap;}

  .axis-body{border-top:1px solid var(--line);}
  .axis-group.collapsed .axis-body{display:none;}

  .goal-block{padding:10px 16px 4px;}
  .goal-title{
    font-size:12.5px;color:var(--ink-faint);padding:8px 0 6px;
    border-bottom:1px dashed var(--line);margin-bottom:4px;
  }

  .row{
    display:grid;
    grid-template-columns: 1fr 170px 130px 150px 34px;
    gap:14px;align-items:start;padding:12px 4px;border-bottom:1px solid var(--line);
  }
  .row:last-child{border-bottom:none;}
  @media (max-width:820px){
    .row{grid-template-columns:1fr;gap:8px;padding:14px 4px;}
    .row .col-status, .row .col-progress, .row .col-owner{width:100%;}
  }

  .col-main .initiative-name{font-weight:500;font-size:14px;color:var(--ink);}
  .col-main .indicator{color:var(--ink-faint);font-size:11.5px;margin-top:3px;}

  .col-owner{font-size:12.5px;color:var(--ink-soft);align-self:center;}

  .status-select{
    width:100%;border:1px solid var(--line-strong);border-radius:7px;padding:7px 8px;
    font-family:inherit;font-size:12.5px;cursor:pointer;font-weight:500;
    background:var(--status-none-bg);color:var(--status-none);border-color:transparent;
  }
  .status-select[data-status="قيد التنفيذ"]{background:var(--status-progress-bg);color:var(--status-progress);}
  .status-select[data-status="مكتمل"]{background:var(--status-done-bg);color:var(--status-done);}
  .status-select[data-status="متعثر"]{background:var(--status-stuck-bg);color:var(--status-stuck);}

  .progress-cell{display:flex;align-items:center;}
  .prog-icon-btn{
    border:none;background:none;padding:0;cursor:pointer;display:flex;align-items:center;gap:8px;
    font-family:inherit;color:var(--ink-soft);
  }
  .prog-icon-btn:disabled{cursor:default;}
  .prog-icon-btn .ring-wrap{position:relative;width:34px;height:34px;flex:0 0 auto;}
  .prog-icon-btn .ring-wrap svg{width:34px;height:34px;}
  .prog-icon-btn .ring-num{
    position:absolute;inset:0;display:flex;align-items:center;justify-content:center;
    font-size:9.5px;font-weight:700;font-variant-numeric:tabular-nums;
  }
  .prog-icon-btn .prog-label{font-size:11.5px;}

  .progress-panel{display:none;grid-column:1/-1;align-items:center;gap:10px;margin-top:8px;}
  .progress-panel.open{display:flex;}
  .progress-panel input[type=range]{flex:1;accent-color:var(--accent);cursor:pointer;}
  .progress-panel .pct{font-size:12px;color:var(--ink-soft);width:32px;text-align:left;font-variant-numeric:tabular-nums;}

  .note-btn{
    width:32px;height:32px;border-radius:7px;border:1px solid var(--line-strong);
    background:var(--surface);color:var(--ink-faint);cursor:pointer;font-size:14px;
    display:flex;align-items:center;justify-content:center;position:relative;
  }
  .note-btn.has-note{color:var(--gold);border-color:var(--gold);}
  .note-panel{
    display:none;margin-top:8px;grid-column:1/-1;
  }
  .note-panel.open{display:block;}
  .note-panel textarea{
    width:100%;border:1px solid var(--line-strong);border-radius:7px;padding:9px 10px;
    font-family:inherit;font-size:13px;background:var(--bg);color:var(--ink);resize:vertical;min-height:56px;
  }

  select:disabled, input:disabled, textarea:disabled, button.locked{
    opacity:.65;cursor:not-allowed !important;pointer-events:none;
  }

  .empty-state{padding:40px 20px;text-align:center;color:var(--ink-faint);font-size:14px;}

  .save-toast{
    position:fixed;bottom:20px;left:50%;transform:translateX(-50%) translateY(20px);
    background:var(--ink);color:#fff;padding:9px 18px;border-radius:20px;font-size:13px;
    opacity:0;transition:opacity .25s ease, transform .25s ease;pointer-events:none;z-index:50;
  }
  .save-toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

  .footer-note{
    text-align:center;color:var(--ink-faint);font-size:12px;margin-top:26px;
  }
</style>
</head>
<body>
<div class="wrap">

  <div class="topbar">
    <div class="titleblock">
      <div class="eyebrow">متابعة إلكترونية حية</div>
      <h1>الخطة التشغيلية للعام الدراسي 1448هـ</h1>
      <p id="subline">61 مبادرة موزعة على 5 محاور استراتيجية — إعداد ومتابعة أ. لطيفه السماعيل</p>
    </div>
    <div class="actions">
      <button class="btn" id="viewToggleBtn" onclick="toggleViewMode()">عرض فقط</button>
      <button class="btn primary" id="copyLinkBtn" onclick="copyViewLink()">نسخ رابط للمشاهدة فقط</button>
    </div>
  </div>

  <div class="view-banner" id="viewBanner">
    🔒 أنت تتصفح بوضع العرض فقط عبر رابط مخصص — لا يمكن تعديل البيانات من هذه الصفحة.
  </div>

  <div class="stats">
    <div class="stat-card ring-card">
      <svg width="58" height="58" viewBox="0 0 58 58">
        <circle cx="29" cy="29" r="24" fill="none" stroke="#E4DFD3" stroke-width="7"/>
        <circle id="ringFg" cx="29" cy="29" r="24" fill="none" stroke="#0E6B4C" stroke-width="7"
          stroke-linecap="round" stroke-dasharray="150.8" stroke-dashoffset="150.8"
          transform="rotate(-90 29 29)"/>
      </svg>
      <div>
        <div class="ring-num" id="ringPct">٠٪</div>
        <div class="ring-label">نسبة الإنجاز الكلية</div>
      </div>
    </div>
    <div class="stat-card"><div class="num" id="statTotal">0</div><div class="label">إجمالي المبادرات</div></div>
    <div class="stat-card done"><div class="num" id="statDone">0</div><div class="label">مكتملة</div></div>
    <div class="stat-card progress"><div class="num" id="statProgress">0</div><div class="label">قيد التنفيذ</div></div>
    <div class="stat-card none"><div class="num" id="statNone">0</div><div class="label">لم تبدأ</div></div>
  </div>

  <div class="filters">
    <input type="text" id="searchInput" placeholder="ابحث عن مبادرة أو مسؤولة التنفيذ...">
    <select id="axisFilter"><option value="">كل المحاور</option></select>
    <select id="statusFilter">
      <option value="">كل الحالات</option>
      <option value="لم تبدأ">لم تبدأ</option>
      <option value="قيد التنفيذ">قيد التنفيذ</option>
      <option value="مكتمل">مكتمل</option>
      <option value="متعثر">متعثر</option>
    </select>
    <span class="count" id="filterCount"></span>
  </div>

  <div id="axisContainer"></div>

</div>

<div class="save-toast" id="saveToast">تم حفظ التحديث</div>

<script>
const PLAN_DATA = [{"owner": "أ.لطيفه السماعيل", "initiative": "إعداد خطة النشاط الطلابي", "indicator": "١-١-١", "goal": "توفر المدرسة خططا لبرامجها وتتابع تنفيذها", "strategic": "ضمان وصول التعليم للجميع", "axis": "التعليم للجميع", "id": 1}, {"owner": "أ.فاطمة الأحمد", "initiative": "إعداد خطة التوجيه الطلابي", "indicator": "١-١-١", "goal": "توفر المدرسة خططا لبرامجها وتتابع تنفيذها", "strategic": "ضمان وصول التعليم للجميع", "axis": "التعليم للجميع", "id": 2}, {"owner": "أ.ليلى بالحارث", "initiative": "إعداد خطة التوجيه الصحي", "indicator": "١-١-١", "goal": "توفر المدرسة خططا لبرامجها وتتابع تنفيذها", "strategic": "ضمان وصول التعليم للجميع", "axis": "التعليم للجميع", "id": 3}, {"owner": "أ.خديجة الهفوفي", "initiative": "إعداد خطة رعاية الموهوبين", "indicator": "١-١-١", "goal": "توفر المدرسة خططا لبرامجها وتتابع تنفيذها", "strategic": "ضمان وصول التعليم للجميع", "axis": "التعليم للجميع", "id": 4}, {"owner": "أ.رملة الجعيدان", "initiative": "مبادرة المدرسة الخضراء", "indicator": "١-٢-١", "goal": "تهيئة البيئة المدرسية لدعم العملية التعليمية", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 5}, {"owner": "أ.فدواء المجلجل", "initiative": "تهيئة مرافق الرياضة البدنية", "indicator": "١-٢-١", "goal": "توفر المدرسة برامج لتهيئة الطالبات وتعزيز مستوياتهن ودعمهن نفسيا واجتماعيا", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 6}, {"owner": "أ.خلود العطية", "initiative": "تحسين ساحة الاصطفاف", "indicator": "١-٢-١", "goal": "توفر المدرسة برامج لتهيئة الطالبات وتعزيز مستوياتهن ودعمهن نفسيا واجتماعيا", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 7}, {"owner": "معلمات المواد", "initiative": "برامج علاجية للطالبات الضعيفات", "indicator": "١-٢-١", "goal": "توفر المدرسة برامج لتهيئة الطالبات وتعزيز مستوياتهن ودعمهن نفسيا واجتماعيا", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 8}, {"owner": "أ.فاطمة الأحمد", "initiative": "التهيئة الارشادية للاختبارات", "indicator": "١-٢-١", "goal": "توفر المدرسة برامج لتهيئة الطالبات وتعزيز مستوياتهن ودعمهن نفسيا واجتماعيا", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 9}, {"owner": "أ. أميرة الفايز", "initiative": "التهيئة للاختبارات الوطنية (نافس)", "indicator": "١-٢-١", "goal": "توفر المدرسة برامج لتهيئة الطالبات وتعزيز مستوياتهن ودعمهن نفسيا واجتماعيا", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 10}, {"owner": "أ.نسرين الفرحان - أ.فاطمة الأحمد", "initiative": "اليوم التمهيدي – أسبوع التهيئة", "indicator": "١-٢-١", "goal": "توفر المدرسة برامج لتهيئة الطالبات وتعزيز مستوياتهن ودعمهن نفسيا واجتماعيا", "strategic": "تطوير بيئة مدرسية آمنة وابتكارية", "axis": "رحلة التعليم", "id": 11}, {"owner": "أ.عواطف الضبعان", "initiative": "برنامج سفراء القيم والتطوع", "indicator": "١-٢-١ / ٣-٢-١", "goal": "تجسيد القيم في الممارسة اليومية والأعمال التطوعية", "strategic": "تعزيز القيم والهوية الوطنية و تفعيل المناسبات الوطنية", "axis": "رحلة التعليم", "id": 12}, {"owner": "أ.سعاد المجلجل", "initiative": "برنامج انضباطي سر تميزي", "indicator": "١-٢-١ / ٣-٢-١", "goal": "تجسيد القيم في الممارسة اليومية والأعمال التطوعية", "strategic": "تعزيز القيم والهوية الوطنية و تفعيل المناسبات الوطنية", "axis": "رحلة التعليم", "id": 13}, {"owner": "أ.لطيفه السماعيل", "initiative": "برنامج اليوم الوطني", "indicator": "١-٢-١ / ٣-٢-١", "goal": "تجسيد القيم في الممارسة اليومية والأعمال التطوعية", "strategic": "تعزيز القيم والهوية الوطنية و تفعيل المناسبات الوطنية", "axis": "رحلة التعليم", "id": 14}, {"owner": "أ.لطيفه السماعيل", "initiative": "برنامج يوم التأسيس", "indicator": "١-٢-١ / ٣-٢-١", "goal": "تجسيد القيم في الممارسة اليومية والأعمال التطوعية", "strategic": "تعزيز القيم والهوية الوطنية و تفعيل المناسبات الوطنية", "axis": "رحلة التعليم", "id": 15}, {"owner": "أ.نجوى الباذر", "initiative": "مبادرة المواطنة الرقمية", "indicator": "١-٢-١ / ٣-٢-١", "goal": "تجسيد القيم في الممارسة اليومية والأعمال التطوعية", "strategic": "تعزيز القيم والهوية الوطنية و تفعيل المناسبات الوطنية", "axis": "رحلة التعليم", "id": 16}, {"owner": "أ.حنان الغافلي", "initiative": "مبادرة الرعاة ( شراكة المدرسة مع أولياء الأمور )", "indicator": "١-٣-١", "goal": "رفع مشاركة الأسرة في تطوير الأبناء", "strategic": "تعزيز شراكة المدارس مع المجتمع والأسرة", "axis": "رحلة التعليم", "id": 17}, {"owner": "أ.حنان الغافلي", "initiative": "الشراكة مع معهد إبداعات هجرية", "indicator": "١-٣-١", "goal": "رفع مشاركة الأسرة في تطوير الأبناء", "strategic": "تعزيز شراكة المدارس مع المجتمع والأسرة", "axis": "رحلة التعليم", "id": 18}, {"owner": "أ.حنان الغافلي", "initiative": "الشراكة مع مركز وقاية الخليج الطبي", "indicator": "١-٣-١", "goal": "رفع مشاركة الأسرة في تطوير الأبناء", "strategic": "تعزيز شراكة المدارس مع المجتمع والأسرة", "axis": "رحلة التعليم", "id": 19}, {"owner": "أ.إيمان الحسون - أ.وضحى السعدون", "initiative": "تشكيل مجتمعات التعلم المهنية حسب التخصصات", "indicator": "١-٤-١", "goal": "١-رفع كفاءة المعلمات وتعزيز جاهزيتهن لاجتياز الرخصة المهنية (خطة التطوير المهني)", "strategic": "تطوير كفاءات الموارد البشرية والثقافة المؤسسية", "axis": "التميز المؤسسي", "id": 20}, {"owner": "أ.إيمان الحسون - أ.وضحى السعدون", "initiative": "حصر الاحتياج التدريبي للمعلمات سجل التطوير المهني", "indicator": "١-٤-١", "goal": "١-رفع كفاءة المعلمات وتعزيز جاهزيتهن لاجتياز الرخصة المهنية (خطة التطوير المهني)", "strategic": "تطوير كفاءات الموارد البشرية والثقافة المؤسسية", "axis": "التميز المؤسسي", "id": 21}, {"owner": "أ.إيمان الحسون - أ.وضحى السعدون", "initiative": "الزيارات الصفية المتبادلة", "indicator": "١-٤-١", "goal": "١-رفع كفاءة المعلمات وتعزيز جاهزيتهن لاجتياز الرخصة المهنية (خطة التطوير المهني)", "strategic": "تطوير كفاءات الموارد البشرية والثقافة المؤسسية", "axis": "التميز المؤسسي", "id": 22}, {"owner": "أ.لطيفه السماعيل", "initiative": "مبادرة الذكاء الاصطناعي في العلوم", "indicator": "١-٤-١", "goal": "٢-تطوير مهارات المعلمات في توظيف التقنية و التعلم الالكتروني في التعليم", "strategic": "إثراء التجربة الرقمية للتعليم", "axis": "التميز المؤسسي", "id": 23}, {"owner": "أ.وسام المسبح", "initiative": "ورشة تعلم وامرح بالانجليزي", "indicator": "١-٤-١", "goal": "٢-تطوير مهارات المعلمات في توظيف التقنية و التعلم الالكتروني في التعليم", "strategic": "إثراء التجربة الرقمية للتعليم", "axis": "التميز المؤسسي", "id": 24}, {"owner": "أ.شيخة الجناع", "initiative": "ورشة الفهم القرائي في تيمز", "indicator": "١-٤-١", "goal": "٢-تطوير مهارات المعلمات في توظيف التقنية و التعلم الالكتروني في التعليم", "strategic": "إثراء التجربة الرقمية للتعليم", "axis": "التميز المؤسسي", "id": 25}, {"owner": "أ.خلود القاسم", "initiative": "ساعة دعم", "indicator": "١-٤-١", "goal": "٢-تطوير مهارات المعلمات في توظيف التقنية و التعلم الالكتروني في التعليم", "strategic": "إثراء التجربة الرقمية للتعليم", "axis": "التميز المؤسسي", "id": 26}, {"owner": "أ.إيمان الحسون", "initiative": "آليات معالجة الطوارئ ( سد العجز )", "indicator": "١-٤-١", "goal": "ترسيخ ثقافة المساءلة و الشفافية في جميع العمليات التعليمية", "strategic": "ضمان الالتزام وإدارة المخاطر في الإدارة العامة للتعليم", "axis": "التميز المؤسسي", "id": 27}, {"owner": "أ.أحلام الداوود", "initiative": "مبادرة تعزيز بيئة العمل الإيجابية التي تدعم الابداع و الرضا الوظيفي", "indicator": "١-٤-١", "goal": "تعزيز بيئة العمل الإيجابية التي تدعم الابداع و الرضا الوظيفي", "strategic": "بناء الثقافة المؤسسية", "axis": "التميز المؤسسي", "id": 28}, {"owner": "أ.أحلام الداوود", "initiative": "سجل العمل التعاوني", "indicator": "١-٤-١", "goal": "تعزيز بيئة العمل الإيجابية التي تدعم الابداع و الرضا الوظيفي", "strategic": "بناء الثقافة المؤسسية", "axis": "التميز المؤسسي", "id": 29}, {"owner": "أ.إيمان الحسون", "initiative": "سجل التقويم الذاتي", "indicator": "١-٤-١", "goal": "تطبق معايير التقويم الذاتي", "strategic": "تطبق المدرسة معايير التقويم الذاتي", "axis": "التميز المؤسسي", "id": 30}, {"owner": "أ.رجاء الجميعي – أ.عبير العبود", "initiative": "برنامج قارئ اليوم قائد الغد", "indicator": "٢-١-١", "goal": "رفع مستوى اتقان الطالبات في المهارات الأساسية", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 31}, {"owner": "أ.وسام المسبح - أ.خلود العطية", "initiative": "مبادرة we can", "indicator": "٢-١-١", "goal": "رفع مستوى اتقان الطالبات في المهارات الأساسية", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 32}, {"owner": "أ.نجوى الباذر - أ.انشراح الفضلي", "initiative": "برنامج رياضياتنا تقرأ و تكتب", "indicator": "٢-١-١", "goal": "رفع مستوى اتقان الطالبات في المهارات الأساسية", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 33}, {"owner": "معلمات العلوم", "initiative": "مبادرة علماء المستقبل", "indicator": "٢-١-١", "goal": "رفع مستوى اتقان الطالبات في المهارات الأساسية", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 34}, {"owner": "أ.أميرة الفايز", "initiative": "برنامج ماراثون نافس", "indicator": "٢-١-١", "goal": "رفع مستوى إتقان الطالبات للمهارات الأساسية في مواد نافس خلال الفصل العام الدراسي 1448", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 35}, {"owner": "أ.أميرة الفايز - أ.لطيفه السماعيل", "initiative": "البحث الإجرائي ( العلوم )", "indicator": "٢-١-١", "goal": "رفع مستوى إتقان الطالبات للمهارات الأساسية في مواد نافس خلال الفصل العام الدراسي 1448", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 36}, {"owner": "معلمات الرياضيات", "initiative": "البحث الإجرائي ( الرياضيات )", "indicator": "٢-١-١", "goal": "رفع مستوى إتقان الطالبات للمهارات الأساسية في مواد نافس خلال الفصل العام الدراسي 1448", "strategic": "بناء خبرات التعلم", "axis": "جودة التعليم", "id": 37}, {"owner": "أ. لطيفه السماعيل", "initiative": "ورشة التعلم النشط(نسبة المعلمات المطبقات لاستراتيجيات التعلم الحديثة )", "indicator": "٢-٢-١", "goal": "تطبق المدرسة أساليب و أدوات متنوعة للكشف عن مستويات المتعلمين لتقويم نتائج التعلم وتحسينها", "strategic": "تقويم التعلم", "axis": "جودة التعليم", "id": 38}, {"owner": "جميع المعلمات", "initiative": "مبادرة أبعاد (تصنيف الطالبات وفق مستوياتهن و أنماط التعلم – تهيئة البيئة الصفية", "indicator": "٢-٢-١", "goal": "تطبق المدرسة أساليب و أدوات متنوعة للكشف عن مستويات المتعلمين لتقويم نتائج التعلم وتحسينها", "strategic": "تقويم التعلم", "axis": "جودة التعليم", "id": 39}, {"owner": "أ.نسرين الفرحان", "initiative": "برنامج نحو نواتج تعلم أفضل(تحليل نتائج الاختبار التشخيصي والاختبارات الفترية )", "indicator": "٢-٢-١", "goal": "تطبق المدرسة أساليب و أدوات متنوعة للكشف عن مستويات المتعلمين لتقويم نتائج التعلم وتحسينها", "strategic": "تقويم التعلم", "axis": "جودة التعليم", "id": 40}, {"owner": "أ.عبير عسيري", "initiative": "بناء الخطط العلاجية والاثرائية لدعم المستوى التعليمي للطالبات", "indicator": "٢-٢-١", "goal": "تطبق المدرسة أساليب و أدوات متنوعة للكشف عن مستويات المتعلمين لتقويم نتائج التعلم وتحسينها", "strategic": "تقويم التعلم", "axis": "جودة التعليم", "id": 41}, {"owner": "أ.نسرين الفرحان", "initiative": "تحقق الطالبات نتائج متقدمة في الاختبار الوطني نافس", "indicator": "٣-١-١", "goal": "تحقق الطالبات نتائج مرتفعة في الاختبارات الداخلية والاختبارات الوطنية (نافس)", "strategic": "نواتج التعلم والتحصيل العلمي", "axis": "جودة التعليم", "id": 42}, {"owner": "أ.نسرين الفرحان", "initiative": "تحقق الطالبات نتائج متقدمة في الاختبارات على مستوى المدرسة", "indicator": "٣-١-١", "goal": "تحقق الطالبات نتائج مرتفعة في الاختبارات الداخلية والاختبارات الوطنية (نافس)", "strategic": "نواتج التعلم والتحصيل العلمي", "axis": "جودة التعليم", "id": 43}, {"owner": "أ.نسرين الفرحان", "initiative": "تحسن مستوى المدرسة في بطاقة نافس", "indicator": "٣-١-١", "goal": "تحقق الطالبات نتائج مرتفعة في الاختبارات الداخلية والاختبارات الوطنية (نافس)", "strategic": "نواتج التعلم والتحصيل العلمي", "axis": "جودة التعليم", "id": 44}, {"owner": "أ،نجوى الباذر", "initiative": "استمارة قياس رضا المستفيد", "indicator": "٣-٢-١", "goal": "تعزز المدرسة بناء العلاقات الإيجابية مع المجتمع المدرسي", "strategic": "تحسين تجربة المستفيدين", "axis": "جودة التعليم", "id": 45}, {"owner": "أ.نسرين الفرحان", "initiative": "برنامج الاستقبال والشكاوى والمقترحات", "indicator": "٣-٢-١", "goal": "تعزز المدرسة بناء العلاقات الإيجابية مع المجتمع المدرسي", "strategic": "تحسين تجربة المستفيدين", "axis": "جودة التعليم", "id": 46}, {"owner": "أ.فاطمة الأحمد", "initiative": "تفعيل قنوات التواصل", "indicator": "٣-٢-١", "goal": "تعزز المدرسة بناء العلاقات الإيجابية مع المجتمع المدرسي", "strategic": "تحسين تجربة المستفيدين", "axis": "جودة التعليم", "id": 47}, {"owner": "أ.لطيفه السماعيل", "initiative": "مبادرة يوم لطفل العالمي", "indicator": "١-٥-١", "goal": "تطبق المدرسة لوائح وأنظمة حقوق الطفل و حمايته", "strategic": "تطبيق لوائح حقوق المتعلمات وحمايتهم", "axis": "جودة التعليم", "id": 48}, {"owner": "أ.فاطمة الأحمد", "initiative": "برنامج التعريف بحقوق المتعلمين وخطط مساندة الطفل", "indicator": "١-٥-١", "goal": "تطبق المدرسة لوائح وأنظمة حقوق الطفل و حمايته", "strategic": "تطبيق لوائح حقوق المتعلمات وحمايتهم", "axis": "جودة التعليم", "id": 49}, {"owner": "أ.خديجة السلمان", "initiative": "استمارة المبنى المدرسي", "indicator": "٤-١-١", "goal": "توفر المدرسة مبنى مدرسي مستوفي للشروط المعتمدة من حيث النوع والخدمات المساندة", "strategic": "توفير البيئة التعليمية الآمنة و الملائمة", "axis": "المبنى المدرسي", "id": 50}, {"owner": "أ.أحلام الداوود", "initiative": "استثمار مرافق المدرسة لتلبي احتياجات المتعلمات", "indicator": "٤-١-١", "goal": "توفر المدرسة مبنى مدرسي مستوفي للشروط المعتمدة من حيث النوع والخدمات المساندة", "strategic": "توفير البيئة التعليمية الآمنة و الملائمة", "axis": "المبنى المدرسي", "id": 51}, {"owner": "أ.خديجة السلمان", "initiative": "برنامج لحظة سلامة", "indicator": "٤-١-١", "goal": "توفر المدرسة مبنى مدرسي مستوفي للشروط المعتمدة من حيث النوع والخدمات المساندة", "strategic": "توفير البيئة التعليمية الآمنة و الملائمة", "axis": "المبنى المدرسي", "id": 52}, {"owner": "أ.رملة الجعيدان", "initiative": "مبادرة مدرستي أجمل – مسابقة أجمل فصل", "indicator": "٤-١-١", "goal": "توفر المدرسة مبنى مدرسي مستوفي للشروط المعتمدة من حيث النوع والخدمات المساندة", "strategic": "توفير البيئة التعليمية الآمنة و الملائمة", "axis": "المبنى المدرسي", "id": 53}, {"owner": "أ.خديجة السلمان", "initiative": "خطة الإخلاء", "indicator": "٤-٢-١", "goal": "يتوفر في المبنى المدرسي جميع متطلبات الأمن والسلامة", "strategic": "تحافظ المدرسة على قواعد الأمن والسلامة", "axis": "المبنى المدرسي", "id": 54}, {"owner": "أ.أحلام الداوود", "initiative": "توفير طفاية حريق و كاشف دخان في جميع مرافق المدرسة", "indicator": "٤-٢-١", "goal": "يتوفر في المبنى المدرسي جميع متطلبات الأمن والسلامة", "strategic": "تحافظ المدرسة على قواعد الأمن والسلامة", "axis": "المبنى المدرسي", "id": 55}, {"owner": "أ.أحلام الداوود", "initiative": "تتابع المدرسة صيانة المبنى وجميع مرافقه و تجهيزاته بشكل دوري", "indicator": "٤-٢-١", "goal": "يتوفر في المبنى المدرسي جميع متطلبات الأمن والسلامة", "strategic": "تحافظ المدرسة على قواعد الأمن والسلامة", "axis": "المبنى المدرسي", "id": 56}, {"owner": "أ.خديجة السلمان", "initiative": "برنامج لحظة سلامة", "indicator": "٤-٢-١", "goal": "يتوفر في المبنى المدرسي جميع متطلبات الأمن والسلامة", "strategic": "تحافظ المدرسة على قواعد الأمن والسلامة", "axis": "المبنى المدرسي", "id": 57}, {"owner": "أ.إيمان الحسون", "initiative": "برنامج خطة انفاق فترية", "indicator": "١-٤-١", "goal": "تعزيز ثقافة الترشيد و الاستهلاك.", "strategic": "إدارة الموارد المالية لضمان سير اليوم الدراسي دون عائق", "axis": "المبنى المدرسي", "id": 58}, {"owner": "أ.إيمان الحسون - أ.نجوى الباذر", "initiative": "مراجعة مالية دورية", "indicator": "١-٤-١", "goal": "٢-إدارة الموارد المالية بما يضمن الاستدامة لها", "strategic": "إدارة الموارد المالية لضمان سير اليوم الدراسي دون عائق", "axis": "المبنى المدرسي", "id": 59}, {"owner": "أ.إيمان الحسون - أ.لطيفه السماعيل", "initiative": "مبادرة المدرسة الرقمية", "indicator": "١-٤-١", "goal": "٢-إدارة الموارد المالية بما يضمن الاستدامة لها", "strategic": "إدارة الموارد المالية لضمان سير اليوم الدراسي دون عائق", "axis": "المبنى المدرسي", "id": 60}, {"owner": "أ. لطيفه السماعيل", "initiative": "مبادرة إعداد ومتابعة الخطة التشغيلية الكترونيا", "indicator": "١-٤-١", "goal": "٢-إدارة الموارد المالية بما يضمن الاستدامة لها", "strategic": "إدارة الموارد المالية لضمان سير اليوم الدراسي دون عائق", "axis": "المبنى المدرسي", "id": 61}];

const AXIS_COLORS = {};
const axisOrder = [];
PLAN_DATA.forEach(d => { if(!axisOrder.includes(d.axis)) axisOrder.push(d.axis); });
const palette = ['var(--axis-1)','var(--axis-2)','var(--axis-3)','var(--axis-4)','var(--axis-5)'];
axisOrder.forEach((a,i)=> AXIS_COLORS[a] = palette[i % palette.length]);

const STATUS_OPTIONS = ["لم تبدأ","قيد التنفيذ","مكتمل","متعثر"];
const ARABIC_DIGITS = ['٠','١','٢','٣','٤','٥','٦','٧','٨','٩'];
function toArabicNum(n){ return String(n).replace(/[0-9]/g, d => ARABIC_DIGITS[d]); }

let statusMap = {};       // { id: {status, progress, notes} }
let storageVersion = null;
let saveTimer = null;

const urlParams = new URLSearchParams(window.location.search);
let forcedView = urlParams.get('view') === '1';
let viewOnly = forcedView;

const STORAGE_KEY = 'plan-status-map';

async function loadStatus(){
  try{
    const res = await window.storage.get(STORAGE_KEY, true);
    if(res && res.value){
      statusMap = JSON.parse(res.value);
    }
  }catch(e){
    statusMap = {};
  }
  PLAN_DATA.forEach(d=>{
    if(!statusMap[d.id]){
      statusMap[d.id] = {status:"لم تبدأ", progress:0, notes:""};
    }
  });
}

async function persistStatus(){
  try{
    await window.storage.set(STORAGE_KEY, JSON.stringify(statusMap), true);
    showToast();
  }catch(e){
    console.error('تعذر الحفظ', e);
  }
}
function queueSave(){
  clearTimeout(saveTimer);
  saveTimer = setTimeout(persistStatus, 450);
}
function showToast(){
  const t = document.getElementById('saveToast');
  t.classList.add('show');
  clearTimeout(showToast._t);
  showToast._t = setTimeout(()=>t.classList.remove('show'), 1400);
}

function progressColor(pct){
  pct = Number(pct);
  if(pct >= 100) return getComputedStyle(document.documentElement).getPropertyValue('--status-done').trim();
  if(pct >= 67) return '#4CA771';
  if(pct >= 34) return getComputedStyle(document.documentElement).getPropertyValue('--status-progress').trim();
  if(pct > 0) return getComputedStyle(document.documentElement).getPropertyValue('--status-stuck').trim();
  return getComputedStyle(document.documentElement).getPropertyValue('--status-none').trim();
}

function ringSVG(pct, size, strokeWidth, color, showLabel){
  const r = (size - strokeWidth)/2;
  const c = 2 * Math.PI * r;
  const offset = c - (pct/100)*c;
  const cx = size/2, cy = size/2;
  return `
    <svg viewBox="0 0 ${size} ${size}" width="${size}" height="${size}">
      <circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="#E4DFD3" stroke-width="${strokeWidth}"/>
      <circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="${color}" stroke-width="${strokeWidth}"
        stroke-linecap="round" stroke-dasharray="${c}" stroke-dashoffset="${offset}"
        transform="rotate(-90 ${cx} ${cy})"/>
      ${pct>=100 ? `<circle cx="${cx}" cy="${cy}" r="${r-strokeWidth/2-2}" fill="${color}"/>` : ''}
    </svg>
  `;
}

function statusMeta(s){
  if(s==='مكتمل') return {cls:'done'};
  if(s==='قيد التنفيذ') return {cls:'progress'};
  if(s==='متعثر') return {cls:'stuck'};
  return {cls:'none'};
}

function computeStats(list){
  const total = list.length;
  let done=0, prog=0, none=0, stuck=0, sumProgress=0;
  list.forEach(d=>{
    const s = statusMap[d.id];
    sumProgress += (s.status==='مكتمل') ? 100 : Number(s.progress||0);
    if(s.status==='مكتمل') done++;
    else if(s.status==='قيد التنفيذ') prog++;
    else if(s.status==='متعثر') stuck++;
    else none++;
  });
  const overallPct = total ? Math.round(sumProgress/total) : 0;
  return {total, done, prog, none, stuck, overallPct};
}

function renderStats(){
  const st = computeStats(PLAN_DATA);
  document.getElementById('statTotal').textContent = toArabicNum(st.total);
  document.getElementById('statDone').textContent = toArabicNum(st.done);
  document.getElementById('statProgress').textContent = toArabicNum(st.prog);
  document.getElementById('statNone').textContent = toArabicNum(st.none + st.stuck);
  document.getElementById('ringPct').textContent = toArabicNum(st.overallPct) + '٪';
  const circumference = 150.8;
  const offset = circumference - (st.overallPct/100)*circumference;
  document.getElementById('ringFg').style.strokeDashoffset = offset;
}

function populateAxisFilter(){
  const sel = document.getElementById('axisFilter');
  axisOrder.forEach(a=>{
    const opt = document.createElement('option');
    opt.value = a; opt.textContent = a;
    sel.appendChild(opt);
  });
}

function groupData(list){
  const groups = {};
  list.forEach(d=>{
    groups[d.axis] = groups[d.axis] || {axis:d.axis, strategic:new Set(), goals:{}};
    groups[d.axis].strategic.add(d.strategic);
    groups[d.axis].goals[d.goal] = groups[d.axis].goals[d.goal] || [];
    groups[d.axis].goals[d.goal].push(d);
  });
  return groups;
}

let collapsedState = {};

function render(){
  const search = document.getElementById('searchInput').value.trim().toLowerCase();
  const axisF = document.getElementById('axisFilter').value;
  const statusF = document.getElementById('statusFilter').value;

  const filtered = PLAN_DATA.filter(d=>{
    if(axisF && d.axis !== axisF) return false;
    if(statusF && statusMap[d.id].status !== statusF) return false;
    if(search){
      const hay = (d.initiative + ' ' + d.owner + ' ' + d.goal).toLowerCase();
      if(!hay.includes(search)) return false;
    }
    return true;
  });

  document.getElementById('filterCount').textContent = `عرض ${toArabicNum(filtered.length)} من ${toArabicNum(PLAN_DATA.length)}`;

  const container = document.getElementById('axisContainer');
  container.innerHTML = '';

  if(filtered.length === 0){
    container.innerHTML = '<div class="empty-state">لا توجد مبادرات مطابقة لعوامل التصفية الحالية.</div>';
    renderStats();
    return;
  }

  const groups = groupData(filtered);

  axisOrder.forEach(axisName=>{
    const g = groups[axisName];
    if(!g) return;
    const axisItems = Object.values(g.goals).flat();
    const st = computeStats(axisItems);
    const color = AXIS_COLORS[axisName];

    const groupEl = document.createElement('div');
    groupEl.className = 'axis-group' + (collapsedState[axisName] ? ' collapsed' : '');
    groupEl.style.setProperty('--axis-color', color);

    const head = document.createElement('div');
    head.className = 'axis-head';
    head.onclick = ()=>{ collapsedState[axisName] = !collapsedState[axisName]; render(); };
    head.innerHTML = `
      <span class="chev">◀</span>
      <span class="axis-name">${axisName}
        <span class="axis-strategic">${[...g.strategic].join(' · ')}</span>
      </span>
      <span class="axis-meta">
        <span class="axis-count">${toArabicNum(st.done)}/${toArabicNum(st.total)} مكتملة</span>
        <span class="axis-ring" title="نسبة إنجاز المحور: ${toArabicNum(st.overallPct)}٪">
          ${ringSVG(st.overallPct, 30, 4, progressColor(st.overallPct))}
        </span>
      </span>
    `;
    groupEl.appendChild(head);

    const body = document.createElement('div');
    body.className = 'axis-body';

    Object.entries(g.goals).forEach(([goalName, items])=>{
      const goalBlock = document.createElement('div');
      goalBlock.className = 'goal-block';
      goalBlock.innerHTML = `<div class="goal-title">${goalName} ${items[0].indicator ? '· مؤشر '+items[0].indicator : ''}</div>`;

      items.forEach(d=>{
        const s = statusMap[d.id];
        const row = document.createElement('div');
        row.className = 'row';
        row.innerHTML = `
          <div class="col-main">
            <div class="initiative-name">${d.initiative}</div>
          </div>
          <div class="col-owner">${d.owner}</div>
          <div class="col-status">
            <select class="status-select" data-status="${s.status}" ${viewOnly?'disabled':''}>
              ${STATUS_OPTIONS.map(o=>`<option value="${o}" ${o===s.status?'selected':''}>${o}</option>`).join('')}
            </select>
          </div>
          <div class="col-progress progress-cell">
            <button class="prog-icon-btn" title="تعديل نسبة الإنجاز" ${viewOnly?'disabled':''}>
              <span class="ring-wrap">
                ${ringSVG(s.status==='مكتمل'?100:s.progress, 34, 5, progressColor(s.status==='مكتمل'?100:s.progress))}
                <span class="ring-num" style="color:${(s.status==='مكتمل')?'#fff':'var(--ink)'}">${toArabicNum(s.status==='مكتمل'?100:s.progress)}</span>
              </span>
            </button>
          </div>
          <button class="note-btn ${s.notes?'has-note':''}" title="ملاحظات">📝</button>
        `;

        const progWrap = document.createElement('div');
        progWrap.className = 'progress-panel';
        progWrap.innerHTML = `
          <input type="range" min="0" max="100" step="5" value="${s.status==='مكتمل'?100:s.progress}" ${viewOnly||s.status==='مكتمل'?'disabled':''}>
          <span class="pct">${toArabicNum(s.status==='مكتمل'?100:s.progress)}٪</span>
        `;

        const noteWrap = document.createElement('div');
        noteWrap.className = 'note-panel';
        noteWrap.innerHTML = `<textarea placeholder="أضيفي ملاحظة أو تفاصيل التنفيذ..." ${viewOnly?'disabled':''}>${s.notes||''}</textarea>`;

        const selectEl = row.querySelector('.status-select');
        selectEl.addEventListener('change', e=>{
          const val = e.target.value;
          statusMap[d.id].status = val;
          if(val === 'مكتمل') statusMap[d.id].progress = 100;
          e.target.setAttribute('data-status', val);
          queueSave();
          render();
        });

        const progBtn = row.querySelector('.prog-icon-btn');
        progBtn.addEventListener('click', ()=>{
          progWrap.classList.toggle('open');
        });

        const rangeEl = progWrap.querySelector('input[type=range]');
        const pctEl = progWrap.querySelector('.pct');
        const ringWrap = progBtn.querySelector('.ring-wrap');
        rangeEl.addEventListener('input', e=>{
          const val = Number(e.target.value);
          statusMap[d.id].progress = val;
          pctEl.textContent = toArabicNum(val) + '٪';
          const color = progressColor(val);
          ringWrap.innerHTML = ringSVG(val, 34, 5, color) + `<span class="ring-num" style="color:${val>=100?'#fff':'var(--ink)'}">${toArabicNum(val)}</span>`;
          renderStats();
        });
        rangeEl.addEventListener('change', queueSave);

        const noteBtn = row.querySelector('.note-btn');
        noteBtn.addEventListener('click', ()=>{
          noteWrap.classList.toggle('open');
        });
        const textarea = noteWrap.querySelector('textarea');
        textarea.addEventListener('input', e=>{
          statusMap[d.id].notes = e.target.value;
          noteBtn.classList.toggle('has-note', !!e.target.value);
          queueSave();
        });

        goalBlock.appendChild(row);
        goalBlock.appendChild(progWrap);
        goalBlock.appendChild(noteWrap);
      });

      body.appendChild(goalBlock);
    });

    groupEl.appendChild(body);
    container.appendChild(groupEl);
  });

  renderStats();
}

function toggleViewMode(){
  if(forcedView) return;
  viewOnly = !viewOnly;
  document.getElementById('viewToggleBtn').classList.toggle('active', viewOnly);
  document.getElementById('viewToggleBtn').textContent = viewOnly ? 'تفعيل التحرير' : 'عرض فقط';
  render();
}

function copyViewLink(){
  const url = new URL(window.location.href);
  url.searchParams.set('view','1');
  const link = url.toString();
  const done = ()=>{
    const btn = document.getElementById('copyLinkBtn');
    const original = btn.textContent;
    btn.textContent = '✓ تم نسخ الرابط';
    setTimeout(()=>btn.textContent = original, 1800);
  };
  if(navigator.clipboard){
    navigator.clipboard.writeText(link).then(done).catch(()=>prompt('انسخي الرابط:', link));
  } else {
    prompt('انسخي الرابط:', link);
  }
}

async function init(){
  populateAxisFilter();
  await loadStatus();

  if(forcedView){
    document.getElementById('viewBanner').classList.add('show');
    document.getElementById('viewToggleBtn').style.display = 'none';
    document.getElementById('copyLinkBtn').style.display = 'none';
  }

  document.getElementById('searchInput').addEventListener('input', render);
  document.getElementById('axisFilter').addEventListener('change', render);
  document.getElementById('statusFilter').addEventListener('change', render);

  render();
}

init();
</script>
</body>
</html>)Welcome to the plan wiki!
