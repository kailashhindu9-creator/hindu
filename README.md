# hindu
News 
/* ==========================================================================
   BISHNOI MEDIA (बिश्नोई मीडिया) - INTERACTIVE ENGINE
   ========================================================================== */
// Rich Database of News Articles (Authentic Hindi News with high Devanagari fidelity)
const newsDatabase = [
    {
        id: 1,
        category: "environment",
        title: "पर्यावरण संरक्षण का बड़ा संदेश: खेजड़ली में 10,000 देसी वृक्षों का पौधारोपण अभियान शुरू",
        excerpt: "बिश्नोई समाज और स्थानीय युवाओं के साझा प्रयास से राजस्थान के ऐतिहासिक खेजड़ली गांव में मरुस्थलीकरण को रोकने के लिए सघन वृक्षारोपण की पहल की गई है।",
        content: "जोधपुर के निकट ऐतिहासिक गांव खेजड़ली में पर्यावरण संरक्षण और मरुस्थलीकरण को रोकने के लिए एक विशाल सघन वृक्षारोपण अभियान का शुभारंभ किया गया है। स्थानीय युवाओं और बिश्नोई समाज के पर्यावरणविदों ने मिलकर संकल्प लिया है कि वे मानसून से पहले क्षेत्र में 10,000 से अधिक देसी पौधों (जैसे खेजड़ी, रोहिड़ा, नीम) का रोपण करेंगे। इस अभियान का उद्देश्य जैव विविधता को बढ़ाना और मरुस्थलीय पारिस्थितिकी तंत्र को मजबूत बनाना है। युवाओं ने पेड़ों को गोद लेकर उनके बड़े होने तक देखभाल करने की जिम्मेदारी उठाई है।",
        date: "26 मई 2026",
        source: "बिश्नोई मीडिया ब्यूरो",
        image: "https://images.unsplash.com/photo-1542601906990-b4d3fb778b09?auto=format&fit=crop&w=800&q=80",
        readTime: "3 मिनट",
        featured: true
    },
    {
        id: 2,
        category: "environment",
        title: "चिंकारा और काले हिरणों की सुरक्षा के लिए वन्यजीव प्रेमियों ने शुरू की 24x7 गश्ती सेवा",
        excerpt: "पश्चिमी राजस्थान के ग्रामीण इलाकों में वन्यजीवों के शिकार को पूरी तरह रोकने के लिए युवाओं ने मोबाइल पेट्रोलिंग टीमें गठित की हैं।",
        content: "वन्यजीवों के प्रति अनन्य प्रेम का परिचय देते हुए बिश्नोई समाज के युवाओं ने राजस्थान के विभिन्न जिलों में 24x7 वन्यजीव गश्ती दल (Wildlife Patrol Teams) का गठन किया है। ये दल विशेष रूप से चिंकारा, काले हिरण और राज्य पक्षी गोडावण की सुरक्षा के लिए रात-दिन सक्रिय रहेंगे। यदि कहीं भी अवैध शिकार की संदिग्ध गतिविधि देखी जाती है, तो ये दल तुरंत वन विभाग को सूचित करते हैं और मौके पर पहुंचकर वन्यजीवों की रक्षा करते हैं। इसके अलावा गर्मियों में वन्यजीवों के लिए पानी के कुंडों (खेलियों) को भरने का कार्य भी इस दल द्वारा किया जा रहा है।",
        date: "25 मई 2026",
        source: "वन्यजीव प्रभाग",
        image: "https://images.unsplash.com/photo-1484406566174-9da000fda645?auto=format&fit=crop&w=800&q=80",
        readTime: "4 मिनट",
        featured: false
    },
    {
        id: 3,
        category: "national",
        title: "इसरो ने रचा इतिहास: स्वदेशी पुनरुपयोगी प्रक्षेपण यान (RLV) का सफल परीक्षण पूरा",
        excerpt: "भारतीय अंतरिक्ष अनुसंधान संगठन (ISRO) ने भविष्य के किफायती अंतरिक्ष मिशनों के लिए अपने रीयूजेबल लॉन्च व्हीकल का लैंडिंग प्रयोग सफलतापूर्वक किया।",
        content: "भारतीय अंतरिक्ष अनुसंधान संगठन (ISRO) ने आज एक और स्वर्णिम अध्याय लिखते हुए अपने पुनरुपयोगी प्रक्षेपण यान (Reusable Launch Vehicle - RLV) 'अवतार' का सफल लैंडिंग परीक्षण संपन्न किया। चित्रदुर्ग के एयरोनॉटिकल टेस्ट रेंज में हुए इस परीक्षण में यान ने पूरी तरह स्वचालित रूप से रनवे पर सटीक लैंडिंग की। इसरो प्रमुख ने वैज्ञानिकों को बधाई देते हुए कहा कि यह तकनीक भविष्य के उपग्रह प्रक्षेपणों की लागत को 80% तक कम कर देगी और भारत को अंतरिक्ष बाज़ार का वैश्विक लीडर बनाएगी।",
        date: "26 मई 2026",
        source: "राष्ट्रीय विज्ञान डेस्क",
        image: "https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?auto=format&fit=crop&w=800&q=80",
        readTime: "3 मिनट",
        featured: false
    },
    {
        id: 4,
        category: "tech",
        title: "भारत का पहला 100% सोलर-संचालित AI सुपरकंप्यूटिंग सेंटर बंगलुरु में स्थापित",
        excerpt: "पर्यावरण-अनुकूल हरित प्रौद्योगिकी (Green Tech) की ओर बड़ा कदम बढ़ाते हुए नए केंद्र को पूरी तरह सौर ऊर्जा ग्रिड से जोड़ा गया है।",
        content: "बंगलुरु में देश के पहले पूर्णतः सौर ऊर्जा संचालित आर्टिफ़िशियल इंटेलिजेंस (AI) सुपरकंप्यूटर सेंटर का उद्घाटन किया गया। यह सेंटर प्रति सेकेंड अरबों गणनाएं करने में सक्षम अत्याधुनिक चिप्स से लैस है। खास बात यह है कि इस हैवी डेटा सेंटर को चलाने के लिए 100% नवीकरणीय ऊर्जा का उपयोग किया जा रहा है, जिससे सालाना हजारों टन कार्बन उत्सर्जन में कमी आएगी। यह वैश्विक स्तर पर पर्यावरण-अनुकूल डेटा केंद्रों (Green Data Centers) के लिए एक अनुकरणीय उदाहरण बनकर उभरा है।",
        date: "25 मई 2026",
        source: "टेक गैजेट्स रिपोर्ट",
        image: "https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80",
        readTime: "2 मिनट",
        featured: false
    },
    {
        id: 5,
        category: "sports",
        title: "क्रिकेट एशिया कप: भारतीय टीम ने रोमांचक फाइनल में ऑस्ट्रेलिया को मात देकर खिताब किया अपने नाम",
        excerpt: "अंतिम ओवर में भारतीय स्पिनरों ने कसी हुई गेंदबाजी कर मैच का रुख पूरी तरह से भारत की ओर मोड़ दिया।",
        content: "रोमांच की चरम सीमा पर पहुंचे फाइनल मुकाबले में भारतीय क्रिकेट टीम ने आखिरी ओवर में शानदार वापसी करते हुए ऑस्ट्रेलिया को 12 रनों से हरा दिया। भारत की ओर से कप्तान ने शानदार शतकीय पारी खेली, वहीं अंतिम ओवरों में तेज गेंदबाजों और स्पिनर्स की जोड़ी ने शानदार तालमेल दिखाते हुए विपक्षी बल्लेबाजों को रन बनाने से रोके रखा। इस खिताबी जीत के साथ ही देश भर में जश्न का माहौल है और सोशल मीडिया पर खिलाड़ियों को बधाइयां दी जा रही हैं।",
        date: "24 मई 2026",
        source: "खेल समाचार जगत",
        image: "https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=800&q=80",
        readTime: "3 मिनट",
        featured: false
    },
    {
        id: 6,
        category: "entertainment",
        title: "कांस फिल्म फेस्टिवल में भारतीय पर्यावरण आधारित डाक्यूमेंट्री 'द सेवियर्स' को मिला सर्वश्रेष्ठ पुरस्कार",
        excerpt: "राजस्थान के थार मरुस्थल में वन्यजीवों और पर्यावरण की रक्षा करने वाले जांबाज लोगों की कहानी ने वैश्विक दर्शकों का दिल जीता।",
        content: "प्रतिष्ठित कांस फिल्म फेस्टिवल (Cannes Film Festival) में भारतीय सिनेमा ने एक बार फिर अपना परचम लहराया है। मरुस्थल के पर्यावरण संरक्षण और वन्यजीव प्रेम पर आधारित विशेष डाक्यूमेंट्री 'द सेवियर्स' (The Saviours) को गोल्डन आई (L'Œil d'or) पुरस्कार से नवाजा गया है। इस फिल्म में बिश्नोई समाज द्वारा पेड़ों और जीवों की रक्षा के लिए किए जा रहे ऐतिहासिक संघर्ष और वर्तमान पीढ़ी के प्रयासों को बेहद संजीदगी और सिनेमैटिक खूबसूरती के साथ दर्शाया गया है। ज्यूरी के सदस्यों ने फिल्म की भूरी-भूरी प्रशंसा की।",
        date: "26 मई 2026",
        source: "मनोरंजन डेस्क",
        image: "https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?auto=format&fit=crop&w=800&q=80",
        readTime: "3 मिनट",
        featured: false
    },
    {
        id: 7,
        category: "tech",
        title: "भविष्य की तकनीक: वैज्ञानिकों ने विकसित की पानी और हवा से चलने वाली इको-फ्रेंडली कार बैटरी",
        excerpt: "इस नई एयर-वॉटर बैटरी की लाइफ सामान्य लिथियम बैटरी से तीन गुना अधिक होगी और यह पूरी तरह से रिसाइक्लेबल है।",
        content: "आईआईटी दिल्ली के वैज्ञानिकों ने ग्रीन एनर्जी के क्षेत्र में एक क्रांतिकारी आविष्कार करते हुए हवा और पानी की नमी का उपयोग करने वाली सस्टेनेबल मेटल-एयर बैटरी का सफल प्रोटोटाइप तैयार किया है। यह बैटरी जहरीले रसायनों से पूरी तरह मुक्त है और इसका जीवनकाल पारंपरिक इलेक्ट्रिक वाहन बैटरियों की तुलना में 300% अधिक है। इसे रीसायकल करना बेहद आसान और सस्ता होगा, जिससे ई-कचरे की वैश्विक समस्या का एक सुरक्षित समाधान मिल सकेगा।",
        date: "23 मई 2026",
        source: "विज्ञान पत्रिका",
        image: "https://images.unsplash.com/photo-1548345680-f5475ea5df84?auto=format&fit=crop&w=800&q=80",
        readTime: "3 मिनट",
        featured: false
    },
    {
        id: 8,
        category: "national",
        title: "विश्व पर्यावरण शिखर सम्मेलन में भारत ने रखा 'ग्रीन लाइफस्टाइल' का दूरदर्शी ब्लूप्रिंट",
        excerpt: "ग्लोबल वार्मिंग से निपटने के लिए भारतीय जीवन शैली और पारंपरिक टिकाऊ तौर-तरीकों को अपनाने का विश्व स्तर पर आह्वान।",
        content: "पेरिस में आयोजित संयुक्त राष्ट्र पर्यावरण शिखर सम्मेलन में भारतीय प्रतिनिधिमंडल ने पर्यावरण संरक्षण के लिए 'लाइफ' (Lifestyle for Environment) आंदोलन का विस्तार करते हुए एक वैश्विक रूपरेखा प्रस्तुत की। इस ब्लूप्रिंट के तहत जल संरक्षण, प्लास्टिक निषेध, सौर ऊर्जा का घरेलू उपयोग और जैविक कृषि जैसे प्राचीन भारतीय पारंपरिक तौर-तरीकों को विश्वव्यापी पैमाने पर लागू करने की रूपरेखा तैयार की गई है। सम्मेलन के अधिकांश देशों ने इस व्यावहारिक मॉडल का समर्थन किया है।",
        date: "22 मई 2026",
        source: "ग्लोबल फोरम",
        image: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=800&q=80",
        readTime: "4 मिनट",
        featured: false
    }
];
// Breaking News Ticker Headlines Array
const breakingNewsHeadlines = [
    "जोधपुर के खेजड़ली गांव में 10,000 देसी वृक्ष लगाने का सघन अभियान शुरू।",
    "इसरो ने स्वदेशी रीयूजेबल लॉन्च व्हीकल (RLV) का लैंडिंग प्रयोग सफलतापूर्वक किया पूरा।",
    "एशिया कप फाइनल: अंतिम रोमांचक ओवर में भारतीय टीम ने ऑस्ट्रेलिया को 12 रनों से हराकर ट्रॉफी जीती।",
    "राजस्थान में काले हिरण और चिंकारा की सुरक्षा के लिए वन्यजीव प्रेमियों की स्पेशल मोबाइल गश्ती शुरू।",
    "मौसम अलर्ट: जोधपुर संभाग में अगले 48 घंटों में तेज हवाओं के साथ प्री-मानसून बारिश की संभावना।",
    "कांस फिल्म फेस्टिवल में पर्यावरण और वन्यजीवों पर बनी भारतीय डाक्यूमेंट्री 'द सेवियर्स' को मिला सर्वश्रेष्ठ सम्मान।"
];
// State Manager
let currentCategory = "all";
let searchQuery = "";
const userHasVoted = "bishnoi_media_voted";
// DOM Elements Selection
const breakingNewsTicker = document.getElementById("breakingNewsTicker");
const headerTime = document.getElementById("headerTime");
const categoryNav = document.getElementById("categoryNav");
const newsGrid = document.getElementById("newsGrid");
const heroNewsCard = document.getElementById("heroNewsCard");
const gridTitle = document.getElementById("gridTitle");
const newsSearch = document.getElementById("newsSearch");
const searchClear = document.getElementById("searchClear");
// ==========================================================================
// 1. INITIALIZATION & LIVE UTILITIES
// ==========================================================================
document.addEventListener("DOMContentLoaded", () => {
    // Render Date and Clock in elegant Hindi
    updateLiveClock();
    setInterval(updateLiveClock, 60000); // update every minute
    // Render Ticker
    initTicker();
    // Render News (Hero and grid)
    renderNews();
    // Setup Category event listeners
    initCategoryEvents();
    // Setup Search event listeners
    initSearchEvents();
    // Initialize Sidebar Widgets (Live TV, Stocks, Weather, Poll)
    initLiveTV();
    initStocksTracker();
    initWeatherTracker();
    initOpinionPoll();
});
// Update Clock in Hindi format
function updateLiveClock() {
    const days = ["रविवार", "सोमवार", "मंगलवार", "बुधवार", "गुरुवार", "शुक्रवार", "शनिवार"];
    const months = ["जनवरी", "फरवरी", "मार्च", "अप्रैल", "मई", "जून", "जुलाई", "अगस्त", "सितंबर", "अक्टूबर", "नवंबर", "दिसंबर"];
    
    const now = new Date();
    const dayName = days[now.getDay()];
    const dateNum = now.getDate();
    const monthName = months[now.getMonth()];
    const yearNum = now.getFullYear();
    
    let hours = now.getHours();
    let minutes = now.getMinutes();
    const ampm = hours >= 12 ? 'PM' : 'AM';
    hours = hours % 12;
    hours = hours ? hours : 12; // the hour '0' should be '12'
    minutes = minutes < 10 ? '0' + minutes : minutes;
    
    const timeString = `${hours}:${minutes} ${ampm}`;
    headerTime.innerHTML = `<i class="fa-regular fa-clock"></i> ${dayName}, ${dateNum} ${monthName} ${yearNum} | ${timeString}`;
}
// Populate and speed up breaking news marquee
function initTicker() {
    let tickerHtml = "";
    breakingNewsHeadlines.forEach((headline) => {
        tickerHtml += `<span><i class="fa-solid fa-circle-radiation"></i> ${headline}</span>`;
    });
    breakingNewsTicker.innerHTML = tickerHtml;
}
// ==========================================================================
// 2. NEWS RENDER ENGINE & FILTERS
// ==========================================================================
function renderNews() {
    // 1. Filter Database based on category and search query
    let filteredList = newsDatabase;
    // Filter by Category
    if (currentCategory !== "all") {
        filteredList = filteredList.filter(item => item.category === currentCategory);
    }
    // Filter by Search Query
    if (searchQuery.trim() !== "") {
        const query = searchQuery.toLowerCase().trim();
        filteredList = filteredList.filter(item => 
            item.title.toLowerCase().includes(query) || 
            item.excerpt.toLowerCase().includes(query) ||
            item.content.toLowerCase().includes(query)
        );
    }
    // 2. Handle Hero Render (Only show on 'all' or environment categories, and when no active search query)
    if (searchQuery.trim() === "" && (currentCategory === "all" || currentCategory === "environment")) {
        heroNewsCard.style.display = "flex";
        // Find featured environmental article or fallback to first
        const heroArticle = newsDatabase.find(item => item.featured) || newsDatabase[0];
        renderHero(heroArticle);
    } else {
        heroNewsCard.style.display = "none";
    }
    // 3. Render news grid cards
    if (filteredList.length === 0) {
        newsGrid.innerHTML = `
            <div class="no-results-box glass-element">
                <i class="fa-solid fa-face-frown-open"></i>
                <h3>कोई परिणाम नहीं मिला</h3>
                <p>क्षमा करें, आपकी खोज "${searchQuery}" से संबंधित कोई खबर नहीं मिली। कृपया दूसरे शब्दों का प्रयास करें।</p>
            </div>
        `;
        return;
    }
    // Don't show the hero article in the grid to avoid duplication (only if hero is visible)
    let gridList = filteredList;
    if (searchQuery.trim() === "" && (currentCategory === "all" || currentCategory === "environment")) {
        const heroArticle = newsDatabase.find(item => item.featured) || newsDatabase[0];
        gridList = filteredList.filter(item => item.id !== heroArticle.id);
    }
    let gridHtml = "";
    gridList.forEach(item => {
        const catLabel = getCategoryLabel(item.category);
        gridHtml += `
            <article class="news-card glass-element" onclick="showNewsModal(${item.id})">
                <div class="card-img-wrapper">
                    <img src="${item.image}" alt="${item.title}" class="card-img" loading="lazy">
                    <span class="card-category-tag">${catLabel}</span>
                </div>
                <div class="card-body">
                    <h3 class="card-news-title">${item.title}</h3>
                    <p class="card-news-excerpt">${item.excerpt}</p>
                    <div class="card-footer">
                        <span><i class="fa-regular fa-calendar"></i> ${item.date}</span>
                        <span class="card-readmore-btn">पढ़ें <i class="fa-solid fa-arrow-right"></i></span>
                    </div>
                </div>
            </article>
        `;
    });
    newsGrid.innerHTML = gridHtml;
}
// Render Hero Component
function renderHero(article) {
    const catLabel = getCategoryLabel(article.category);
    heroNewsCard.innerHTML = `
        <div class="hero-image-placeholder" style="background-image: url('${article.image}');"></div>
        <div class="hero-card-content" onclick="showNewsModal(${article.id})">
            <span class="hero-tag"><i class="fa-solid fa-star"></i> विशेष कवरेज : ${catLabel}</span>
            <h1 class="hero-title">${article.title}</h1>
            <p class="hero-description">${article.excerpt}</p>
            <div class="hero-meta-row">
                <span><i class="fa-regular fa-user"></i> ${article.source}</span>
                <span><i class="fa-regular fa-calendar"></i> ${article.date}</span>
                <span><i class="fa-regular fa-clock"></i> ${article.readTime} पठन</span>
            </div>
        </div>
    `;
}
// Category helper
function getCategoryLabel(category) {
    switch (category) {
        case "environment": return "पर्यावरण और वन्यजीव";
        case "national": return "देश-विदेश";
        case "tech": return "टेक & विज्ञान";
        case "sports": return "खेल समाचार";
        case "entertainment": return "मनोरंजन";
        default: return "समाचार";
    }
}
// ==========================================================================
// 3. LISTENERS SETUP
// ==========================================================================
function initCategoryEvents() {
    const navItems = categoryNav.querySelectorAll(".nav-item");
    navItems.forEach(item => {
        item.addEventListener("click", () => {
            // Remove active from all
            navItems.forEach(i => i.classList.remove("active"));
            // Add active to clicked
            item.classList.add("active");
            
            // Set state and render
            currentCategory = item.getAttribute("data-category");
            
            // Update Grid Title
            if (currentCategory === "all") {
                gridTitle.textContent = "शीर्ष सुर्खियां (Top Headlines)";
            } else {
                gridTitle.textContent = getCategoryLabel(currentCategory);
            }
            
            renderNews();
        });
    });
}
function initSearchEvents() {
    newsSearch.addEventListener("input", (e) => {
        searchQuery = e.target.value;
        if (searchQuery.trim() !== "") {
            searchClear.style.display = "block";
            gridTitle.textContent = `खोज परिणाम: "${searchQuery}"`;
        } else {
            searchClear.style.display = "none";
            gridTitle.textContent = "शीर्ष सुर्खियां (Top Headlines)";
        }
        renderNews();
    });
    searchClear.addEventListener("click", () => {
        newsSearch.value = "";
        searchQuery = "";
        searchClear.style.display = "none";
        gridTitle.textContent = "शीर्ष सुर्खियां (Top Headlines)";
        renderNews();
    });
}
// ==========================================================================
// 4. DETAILED MODAL VIEWER
// ==========================================================================
function showNewsModal(id) {
    const article = newsDatabase.find(item => item.id === id);
    if (!article) return;
    // Create Modal Element in memory
    const modalOverlay = document.createElement("div");
    modalOverlay.className = "news-modal-overlay";
    modalOverlay.innerHTML = `
        <div class="news-modal-container glass-element">
            <button class="modal-close-btn"><i class="fa-solid fa-xmark"></i></button>
            <div class="modal-body-content">
                <div class="modal-banner" style="background-image: url('${article.image}')">
                    <span class="modal-cat-badge">${getCategoryLabel(article.category)}</span>
                </div>
                <div class="modal-article-header">
                    <h1 class="modal-headline">${article.title}</h1>
                    <div class="modal-meta-strip">
                        <span><i class="fa-solid fa-user-pen"></i> ${article.source}</span>
                        <span><i class="fa-regular fa-calendar"></i> ${article.date}</span>
                        <span><i class="fa-regular fa-clock"></i> ${article.readTime} पठन समय</span>
                    </div>
                </div>
                <div class="modal-article-body">
                    <p>${article.content}</p>
                </div>
                <div class="modal-share-actions">
                    <span class="share-title">इस खबर को साझा करें:</span>
                    <div class="share-btns">
                        <button class="share-btn whatsapp" onclick="alert('WhatsApp पर साझा किया गया!')"><i class="fa-brands fa-whatsapp"></i> WhatsApp</button>
                        <button class="share-btn twitter" onclick="alert('X पर साझा किया गया!')"><i class="fa-brands fa-x-twitter"></i> X</button>
                        <button class="share-btn fb" onclick="alert('Facebook पर साझा किया गया!')"><i class="fa-brands fa-facebook-f"></i> Facebook</button>
                    </div>
                </div>
            </div>
        </div>
    `;
    document.body.appendChild(modalOverlay);
    document.body.style.overflow = "hidden"; // disable scroll of page behind
    // Animate insertion
    setTimeout(() => {
        modalOverlay.classList.add("modal-active");
    }, 10);
    // Close logic
    const closeBtn = modalOverlay.querySelector(".modal-close-btn");
    const closeHandler = () => {
        modalOverlay.classList.remove("modal-active");
        document.body.style.overflow = "auto";
        setTimeout(() => {
            modalOverlay.remove();
        }, 300);
    };
    closeBtn.addEventListener("click", closeHandler);
    modalOverlay.addEventListener("click", (e) => {
        if (e.target === modalOverlay) closeHandler();
    });
}
// Inject Modal styling on the fly into head (to ensure self-containment)
const styleNode = document.createElement("style");
styleNode.textContent = `
.news-modal-overlay {
    position: fixed;
    top: 0; left: 0; width: 100vw; height: 100vh;
    background: rgba(4, 5, 12, 0.75);
    backdrop-filter: blur(12px);
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.3s ease;
    padding: 20px;
}
.news-modal-overlay.modal-active {
    opacity: 1;
}
.news-modal-container {
    width: 100%;
    max-width: 750px;
    max-height: 85vh;
    border-radius: 20px !important;
    overflow-y: auto;
    position: relative;
    transform: scale(0.92);
    transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
    box-shadow: 0 25px 50px -12px rgba(0,0,0,0.8) !important;
}
.news-modal-overlay.modal-active .news-modal-container {
    transform: scale(1);
}
.modal-close-btn {
    position: absolute;
    top: 15px; right: 15px;
    width: 38px; height: 38px;
    border-radius: 50%;
    background: rgba(15, 18, 36, 0.7);
    border: 1px solid rgba(255,255,255,0.1);
    color: #fff;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 10;
    font-size: 1.1rem;
    transition: var(--transition-smooth);
}
.modal-close-btn:hover {
    background: var(--accent-red);
    box-shadow: var(--glow-red);
}
.modal-banner {
    height: 300px;
    background-size: cover;
    background-position: center;
    position: relative;
}
.modal-cat-badge {
    position: absolute;
    bottom: 20px; left: 25px;
    background: var(--accent-green);
    color: #000;
    padding: 5px 15px;
    font-weight: 700;
    border-radius: 4px;
    font-size: 0.8rem;
    box-shadow: var(--glow-green);
}
.modal-article-header {
    padding: 25px 25px 0 25px;
}
.modal-headline {
    font-family: var(--font-body);
    font-size: 1.55rem;
    font-weight: 800;
    line-height: 1.45;
    color: #fff;
    margin-bottom: 12px;
}
.modal-meta-strip {
    display: flex;
    gap: 20px;
    font-size: 0.8rem;
    color: var(--text-secondary);
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 15px;
    flex-wrap: wrap;
}
.modal-meta-strip i {
    color: var(--accent-green);
    margin-right: 5px;
}
.modal-article-body {
    padding: 20px 25px;
    font-size: 0.98rem;
    line-height: 1.75;
    color: var(--text-primary);
    text-align: justify;
}
.modal-share-actions {
    padding: 0 25px 25px 25px;
    border-top: 1px solid var(--glass-border);
    margin-top: 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
}
.share-title {
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--text-secondary);
}
.share-btns {
    display: flex;
    gap: 10px;
}
.share-btn {
    padding: 8px 16px;
    border-radius: 6px;
    font-size: 0.8rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 6px;
    color: #fff;
    transition: filter 0.2s;
}
.share-btn:hover {
    filter: brightness(1.15);
}
.share-btn.whatsapp { background-color: #25d366; }
.share-btn.twitter { background-color: #000; border: 1px solid rgba(255,255,255,0.1); }
.share-btn.fb { background-color: #1877f2; }
@media (max-width: 600px) {
    .modal-banner { height: 180px; }
    .modal-headline { font-size: 1.2rem; }
    .modal-article-header { padding: 15px 15px 0 15px; }
    .modal-article-body { padding: 15px; font-size: 0.92rem; }
    .modal-share-actions { padding: 15px; flex-direction: column; align-items: flex-start; }
    .share-btns { width: 100%; justify-content: space-between; }
}
`;
document.head.appendChild(styleNode);
// ==========================================================================
// 5. SIDEBAR COMPONENT 1: LIVE TV VIDEO PLAYER
// ==========================================================================
function initLiveTV() {
    const livePlayer = document.getElementById("liveVideo");
    const container = livePlayer.parentElement;
    const playPauseBtn = document.getElementById("playPauseBtn");
    const muteBtn = document.getElementById("muteBtn");
    const overlay = container.querySelector(".video-overlay-details");
    const togglePlay = () => {
        if (livePlayer.paused) {
            livePlayer.style.display = "block";
            livePlayer.play().then(() => {
                overlay.style.opacity = "0";
                overlay.style.pointerEvents = "none";
                playPauseBtn.innerHTML = `<i class="fa-solid fa-pause"></i>`;
            }).catch(e => {
                console.error("Video play failed: ", e);
            });
        } else {
            livePlayer.pause();
            overlay.style.opacity = "1";
            overlay.style.pointerEvents = "all";
            playPauseBtn.innerHTML = `<i class="fa-solid fa-play"></i>`;
        }
    };
    container.addEventListener("click", (e) => {
        // Prevent click trigger if button itself is clicked
        if (e.target.closest(".player-controls")) return;
        togglePlay();
    });
    playPauseBtn.addEventListener("click", togglePlay);
    // Mute/Unmute
    muteBtn.addEventListener("click", () => {
        if (livePlayer.muted) {
            livePlayer.muted = false;
            muteBtn.innerHTML = `<i class="fa-solid fa-volume-high"></i>`;
        } else {
            livePlayer.muted = true;
            muteBtn.innerHTML = `<i class="fa-solid fa-volume-xmark"></i>`;
        }
    });
}
// ==========================================================================
// 6. SIDEBAR COMPONENT 2: LIVE STOCKS TICKER
// ==========================================================================
function initStocksTracker() {
    let sensexBase = 75410.25;
    let niftyBase = 22968.40;
    const sensexVal = document.getElementById("sensexVal");
    const niftyVal = document.getElementById("niftyVal");
    const sensexChange = document.getElementById("sensexChange");
    const niftyChange = document.getElementById("niftyChange");
    setInterval(() => {
        // Generate random small float updates (-0.08% to +0.12%)
        const sensexShift = (Math.random() * 60 - 22);
        const niftyShift = (Math.random() * 18 - 6.5);
        sensexBase += sensexShift;
        niftyBase += niftyShift;
        // Formulate positive/negative change percentages
        const sensexPct = (sensexShift >= 0 ? "+" : "") + ((sensexShift / sensexBase) * 100).toFixed(2) + "%";
        const niftyPct = (niftyShift >= 0 ? "+" : "") + ((niftyShift / niftyBase) * 100).toFixed(2) + "%";
        // Update Sensex UI
        sensexVal.textContent = sensexBase.toLocaleString('en-IN', { maximumFractionDigits: 2 });
        updateStockColor(sensexChange, sensexShift, sensexPct);
        // Update Nifty UI
        niftyVal.textContent = niftyBase.toLocaleString('en-IN', { maximumFractionDigits: 2 });
        updateStockColor(niftyChange, niftyShift, niftyPct);
    }, 3500);
}
function updateStockColor(element, shift, pctText) {
    if (shift >= 0) {
        element.className = "index-change positive";
        element.innerHTML = `<i class="fa-solid fa-caret-up"></i> ${pctText} (+${shift.toFixed(2)})`;
    } else {
        element.className = "index-change negative";
        element.innerHTML = `<i class="fa-solid fa-caret-down"></i> ${pctText} (${shift.toFixed(2)})`;
    }
}
// ==========================================================================
// 7. SIDEBAR COMPONENT 3: WEATHER TRACKER
// ==========================================================================
const cityWeatherData = {
    jodhpur: { temp: "38°C", condition: "धूप खिली है", icon: "fa-sun", humidity: "28%", wind: "14 km/h" },
    jaipur: { temp: "36°C", condition: "हल्के बादल", icon: "fa-cloud-sun", humidity: "35%", wind: "12 km/h" },
    delhi: { temp: "39°C", condition: "गर्मी और धूल", icon: "fa-sun-dust", humidity: "20%", wind: "16 km/h" },
    mumbai: { temp: "32°C", condition: "उमस और बारिश", icon: "fa-cloud-showers-water", humidity: "76%", wind: "22 km/h" }
};
function initWeatherTracker() {
    const weatherCitySelect = document.getElementById("weatherCitySelect");
    const weatherTemp = document.getElementById("weatherTemp");
    const weatherCondition = document.getElementById("weatherCondition");
    const weatherIcon = document.getElementById("weatherIcon");
    const weatherHumidity = document.getElementById("weatherHumidity");
    const weatherWind = document.getElementById("weatherWind");
    weatherCitySelect.addEventListener("change", (e) => {
        const city = e.target.value;
        const data = cityWeatherData[city];
        if (!data) return;
        // Apply dynamic fade classes
        weatherTemp.style.opacity = "0.3";
        weatherCondition.style.opacity = "0.3";
        
        setTimeout(() => {
            weatherTemp.textContent = data.temp;
            weatherCondition.textContent = data.condition;
            weatherHumidity.textContent = data.humidity;
            weatherWind.textContent = data.wind;
            // Generate proper weather icon markup
            let iconColorClass = "weather-icon-sun";
            if (data.icon.includes("cloud")) iconColorClass = "weather-icon-cloud";
            
            weatherIcon.innerHTML = `<i class="fa-solid ${data.icon} ${iconColorClass}"></i>`;
            
            weatherTemp.style.opacity = "1";
            weatherCondition.style.opacity = "1";
        }, 150);
    });
}
// Extra weather icon color logic
const weatherIconStyles = document.createElement("style");
weatherIconStyles.textContent = `
.weather-icon-cloud {
    color: #90caf9 !important;
    text-shadow: 0 0 15px rgba(144, 202, 249, 0.4) !important;
}
.weather-icon-dust {
    color: #ffd54f !important;
}
`;
document.head.appendChild(weatherIconStyles);
// ==========================================================================
// 8. SIDEBAR COMPONENT 4: INTERACTIVE VOTING OPINION POLL
// ==========================================================================
function initOpinionPoll() {
    const pollBox = document.getElementById("pollBox");
    const pollOptions = document.getElementById("pollOptions");
    const pollResults = document.getElementById("pollResults");
    
    const optButtons = pollOptions.querySelectorAll(".poll-opt-btn");
    const resetPollBtn = document.getElementById("resetPollBtn");
    // LocalStorage Check
    const checkVote = localStorage.getItem(userHasVoted);
    if (checkVote) {
        showResults(checkVote, false);
    }
    optButtons.forEach(btn => {
        btn.addEventListener("click", () => {
            const selectedOpt = btn.getAttribute("data-option");
            
            // Set storage
            localStorage.setItem(userHasVoted, selectedOpt);
            // Highlight choice
            btn.style.background = "rgba(0, 230, 118, 0.2)";
            btn.style.borderColor = "var(--accent-green)";
            // Show results with slide in delay
            setTimeout(() => {
                showResults(selectedOpt, true);
            }, 600);
        });
    });
    // Reset opinion poll
    resetPollBtn.addEventListener("click", () => {
        localStorage.removeItem(userHasVoted);
        
        // Reset option styling
        optButtons.forEach(btn => {
            btn.style.background = "";
            btn.style.borderColor = "";
        });
        // Toggle UI panels back
        pollResults.style.display = "none";
        pollOptions.style.display = "flex";
    });
}
function showResults(selectedOpt, animate) {
    const pollOptions = document.getElementById("pollOptions");
    const pollResults = document.getElementById("pollResults");
    // Theoretical distribution of total public poll
    let yesVal = 78;
    let noVal = 16;
    let undecidedVal = 6;
    // Adjust distribution dynamically if user votes
    if (selectedOpt === "yes") { yesVal += 1; }
    else if (selectedOpt === "no") { noVal += 1; }
    else if (selectedOpt === "undecided") { undecidedVal += 1; }
    const grandTotal = yesVal + noVal + undecidedVal;
    const yesPct = Math.round((yesVal / grandTotal) * 100);
    const noPct = Math.round((noVal / grandTotal) * 100);
    const undecidedPct = Math.round((undecidedVal / grandTotal) * 100);
    // Update text labels
    document.getElementById("resPercentYes").textContent = `${yesPct}%`;
    document.getElementById("resPercentNo").textContent = `${noPct}%`;
    document.getElementById("resPercentUndecided").textContent = `${undecidedPct}%`;
    // Swap views
    pollOptions.style.display = "none";
    pollResults.style.display = "flex";
    // Grab fill element DOMs
    const fillYes = document.getElementById("resFillYes");
    const fillNo = document.getElementById("resFillNo");
    const fillUndecided = document.getElementById("resFillUndecided");
    if (animate) {
        // Triggers CSS transition of width
        fillYes.style.width = "0%";
        fillNo.style.width = "0%";
        fillUndecided.style.width = "0%";
        
        setTimeout(() => {
            fillYes.style.width = `${yesPct}%`;
            fillNo.style.width = `${noPct}%`;
            fillUndecided.style.width = `${undecidedPct}%`;
        }, 50);
    } else {
        fillYes.style.width = `${yesPct}%`;
        fillNo.style.width = `${noPct}%`;
        fillUndecided.style.width = `${undecidedPct}%`;
    }
}
