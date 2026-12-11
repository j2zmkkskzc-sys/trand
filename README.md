# trand
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>실시간 분야별 뉴스 이슈 대시보드</title>
  <style>
    :root {
      --bg: #f5f7fb;
      --card: #ffffff;
      --primary: #2563eb;
      --accent: #ef4444;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Pretendard", sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 20px;
      line-height: 1.5;
    }
    .container { max-width: 1100px; margin: 0 auto; }
    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }
    h1 { font-size: 1.5rem; }
    .subtitle { font-size: 0.9rem; color: var(--muted); }
    .refresh-btn {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }
    .refresh-btn:active { opacity: 0.85; }
    .tabs {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 8px;
      margin-bottom: 20px;
    }
    .tab-btn {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
      color: var(--text);
    }
    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .grid {
      display: grid;
      grid-template-columns: 1fr 1.6fr;
      gap: 20px;
    }
    @media (max-width: 768px) {
      .grid { grid-template-columns: 1fr; }
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.03);
    }
    .card h2 {
      font-size: 1.15rem;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .rank-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
      cursor: pointer;
    }
    .rank-item:last-child { border-bottom: none; }
    .rank-item:hover { background: #f8fafc; }
    .rank-num {
      width: 26px;
      height: 26px;
      border-radius: 6px;
      background: #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 0.85rem;
    }
    .rank-item:nth-child(-n+3) .rank-num {
      background: var(--accent);
      color: #fff;
    }
    .rank-word { font-weight: 600; flex: 1; }
    .rank-bar-wrap {
      width: 80px;
      height: 8px;
      background: #e2e8f0;
      border-radius: 99px;
      overflow: hidden;
    }
    .rank-bar {
      height: 100%;
      background: var(--accent);
    }
    .rank-count {
      font-size: 0.85rem;
      color: var(--muted);
      min-width: 42px;
      text-align: right;
    }
    .filter-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #dbeafe;
      color: var(--primary);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 12px;
      cursor: pointer;
    }
    .news-item {
      padding: 14px 0;
      border-bottom: 1px solid var(--border);
    }
    .news-item:last-child { border-bottom: none; }
    .news-title {
      display: block;
      font-weight: 600;
      color: var(--text);
      text-decoration: none;
      margin-bottom: 4px;
    }
    .news-title:hover { color: var(--primary); text-decoration: underline; }
    .news-meta { font-size: 0.8rem; color: var(--muted); }
    .status {
      text-align: center;
      padding: 30px 10px;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>📰 실시간 분야별 뉴스 이슈 대시보드</h1>
        <p class="subtitle">언론사 RSS 뉴스 제목에서 키워드 언급 빈도순으로 실시간 순위를 계산합니다.</p>
      </div>
      <button class="refresh-btn" onclick="loadCategory(currentCategory, true)">🔄 새로고침</button>
    </header>

    <div class="tabs" id="categoryTabs"></div>

    <div class="grid">
      <div class="card">
        <h2>🔥 실시간 이슈 TOP 10</h2>
        <div id="keywordList"><div class="status">데이터를 불러오는 중...</div></div>
      </div>

      <div class="card">
        <h2>📑 최신 뉴스 목록 <span id="newsCount" style="font-size:0.9rem; color:var(--muted);"></span></h2>
        <div id="filterArea"></div>
        <div id="newsList"><div class="status">데이터를 불러오는 중...</div></div>
      </div>
    </div>
  </div>

  <script>
    const RSS_FEEDS = {
      "정치": [
        "https://news.sbs.co.kr/news/SectionRssFeed.do?sectionId=01&plink=RSSREADER",
        "https://fs.jtbc.co.kr/RSS/politics.xml"
      ],
      "경제": [
        "https://news.sbs.co.kr/news/SectionRssFeed.do?sectionId=02&plink=RSSREADER",
        "https://fs.jtbc.co.kr/RSS/economy.xml"
      ],
      "사회": [
        "https://news.sbs.co.kr/news/SectionRssFeed.do?sectionId=03&plink=RSSREADER",
        "https://fs.jtbc.co.kr/RSS/society.xml"
      ],
      "IT/과학": [
        "https://news.sbs.co.kr/news/SectionRssFeed.do?sectionId=08&plink=RSSREADER",
        "https://fs.jtbc.co.kr/RSS/science.xml"
      ]
    };

    const STOPWORDS = new Set([
      "속보", "단독", "종합", "오늘", "내일", "이번", "관련", "대해", "위해", "통해",
      "기자", "뉴스", "특파원", "앵커", "다시", "결국", "논란", "이유", "모습", "공개",
      "발표", "진행", "예정", "가능", "확인", "조사", "검토", "추진", "계획", "상황",
      "하는", "있는", "없는", "것으로", "밝혀", "말해", "오전", "오후", "지난해", "올해"
    ]);

    let currentCategory = "정치";
    let selectedKeyword = null;
    let cachedData = {};

    function initTabs() {
      const tabsEl = document.getElementById("categoryTabs");
      tabsEl.innerHTML = "";
      Object.keys(RSS_FEEDS).forEach(cat => {
        const btn = document.createElement("button");
        btn.className = "tab-btn" + (cat === currentCategory ? " active" : "");
        btn.textContent = cat;
        btn.onclick = () => {
          currentCategory = cat;
          selectedKeyword = null;
          initTabs();
          loadCategory(cat, false);
        };
        tabsEl.appendChild(btn);
      });
    }

    async function fetchFeed(rssUrl) {
      const apiUrl = `https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(rssUrl)}`;
      const res = await fetch(apiUrl);
      if (!res.ok) throw new Error("RSS 요청 실패");
      const data = await res.json();
      return data.items || [];
    }

    function extractKeywords(articles) {
      const counts = {};
      articles.forEach(item => {
        const clean = item.title.replace(/[^가-힣\s]/g, " ");
        const words = clean.split(/\s+/);
        words.forEach(w => {
          if (w.length >= 2 && !STOPWORDS.has(w)) {
            counts[w] = (counts[w] || 0) + 1;
          }
        });
      });
      return Object.entries(counts)
        .sort((a, b) => b[1] - a[1])
        .slice(0, 10);
    }

    async function loadCategory(category, forceRefresh = false) {
      const kwEl = document.getElementById("keywordList");
      const newsEl = document.getElementById("newsList");
      kwEl.innerHTML = `<div class="status">뉴스를 수집하고 순위를 분석 중입니다...</div>`;
      newsEl.innerHTML = `<div class="status">기사 목록을 불러오는 중입니다...</div>`;

      try {
        if (!cachedData[category] || forceRefresh) {
          const urls = RSS_FEEDS[category];
          const results = await Promise.all(urls.map(u => fetchFeed(u).catch(() => [])));
          const merged = results.flat();
          // 제목 기준 중복 제거
          const uniqueMap = new Map();
          merged.forEach(item => {
            if (!uniqueMap.has(item.title)) uniqueMap.set(item.title, item);
          });
          const articles = Array.from(uniqueMap.values());
          const keywords = extractKeywords(articles);
          cachedData[category] = { articles, keywords };
        }
        renderDashboard(cachedData[category]);
      } catch (err) {
        kwEl.innerHTML = `<div class="status">데이터를 불러오지 못했습니다. 잠시 후 새로고침해 주세요.</div>`;
        newsEl.innerHTML = "";
      }
    }

    function renderDashboard({ articles, keywords }) {
      const kwEl = document.getElementById("keywordList");
      const newsEl = document.getElementById("newsList");
      const filterEl = document.getElementById("filterArea");
      const countEl = document.getElementById("newsCount");

      if (keywords.length === 0) {
        kwEl.innerHTML = `<div class="status">추출된 키워드가 없습니다.</div>`;
      } else {
        const maxCount = keywords[0][1];
        kwEl.innerHTML = keywords.map(([word, count], idx) => {
          const widthPct = Math.round((count / maxCount) * 100);
          return `
            <div class="rank-item" onclick="toggleKeyword('${word}')">
              <div class="rank-num">${idx + 1}</div>
              <div class="rank-word">${word}</div>
              <div class="rank-bar-wrap"><div class="rank-bar" style="width:${widthPct}%"></div></div>
              <div class="rank-count">${count}회</div>
            </div>
          `;
        }).join("");
      }

      if (selectedKeyword) {
        filterEl.innerHTML = `<div class="filter-badge" onclick="toggleKeyword(null)">필터: #${selectedKeyword} ✕</div>`;
      } else {
        filterEl.innerHTML = "";
      }

      const filtered = selectedKeyword
        ? articles.filter(a => a.title.includes(selectedKeyword))
        : articles;

      countEl.textContent = `(${filtered.length}건)`;

      if (filtered.length === 0) {
        newsEl.innerHTML = `<div class="status">해당 키워드가 포함된 기사가 없습니다.</div>`;
      } else {
        newsEl.innerHTML = filtered.slice(0, 30).map(item => `
          <div class="news-item">
            <a class="news-title" href="${item.link}" target="_blank" rel="noopener noreferrer">${item.title}</a>
            <div class="news-meta">${item.pubDate || ""}</div>
          </div>
        `).join("");
      }
    }

    function toggleKeyword(word) {
      selectedKeyword = (selectedKeyword === word) ? null : word;
      renderDashboard(cachedData[currentCategory]);
    }

    initTabs();
    loadCategory(currentCategory);
  </script>
</body>
</html>
