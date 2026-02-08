AI Financial News Agent & Strategist
Bu proje, finansal haber kaynaklarından gelen verileri gerçek zamanlı olarak işleyen, Google Gemini (Vertex AI) kullanarak 360 derece finansal analiz yapan ve sonuçları aksiyon odaklı bir yatırım terminaline (Google Sheets) dönüştüren tam otomatik bir AI Agent sistemidir.

Proje Genel Bakışı
Geleneksel haber takibi yavaştır ve manuel analiz gerektirir. Bu sistem:

Haberlerdeki gizli piyasa duyarlılığını (sentiment) ölçer.

Bir haberde geçen birden fazla şirketi bağımsız olarak ayrıştırır ve her birine özel Al/Sat/Tut sinyalleri üretir.

Finansal verileri yapılandırılmış (structured) JSON formatına çevirerek bir yatırım veritabanı oluşturur.

🛠️Teknoloji Yığını
Orkestrasyon: n8n (Low-code Automation)

Zeka Modeli: Google Vertex AI / Gemini 2.5 Flash

Veri Depolama: Google Sheets API

Dil: JavaScript (n8n Code Node & Data Flattening)

AI Agent Analiz Katmanları
Sistem, her haberi şu üç kritik katmanda analiz eder:

Derin Temel Analiz: Haberin nakit akışı, operasyonel kârlılık ve pazar payı üzerindeki uzun vadeli etkisini değerlendirir.

Psikolojik Sentiment: Sosyal medya ve perakende yatırımcı topluluklarındaki olası "Hype" veya "Panik Satış" tepkilerini öngörür.

Aksiyon Kararı (0-10): 0 (Hemen Sat) ile 10 (Agresif Alım) arasında bir puan vererek net bir yatırım gerekçesi sunar.

Ticker	  Şirket İsmi 	  Aksiyon Skoru 	Sinyal	    Aksiyon Gerekçesi
TSM	      Taiwan Semi.	  9	              GÜÇLÜ       AL	Jeopolitik risklerin Japonya yatırımıyla proaktif yönetimi.
AMZN	    Amazon.com	    7	              AL	        AWS altyapısına yapılan devasa yatırımın uzun vadeli pazar hakimiyeti etkisi.
CRWD	    CrowdStrike	    2	              GÜÇLÜ SAT	  CEO'nun yüklü miktarda içeriden satışı (insider selling) sonucu oluşan güven kaybı.