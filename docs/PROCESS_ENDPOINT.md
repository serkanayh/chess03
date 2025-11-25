# 📌 Endpoint: `app/api/process/route.ts`  

Bu endpoint, satranç skor kâğıdı OCR sürecinin tamamlanıp tamamlanmadığını kontrol etmek için kullanılır.  
Textract + Lambda tarafından işlenmiş sonuçların S3’e kaydedilmesiyle birlikte frontend bu uç noktayı periyodik olarak (polling) çağırır.  

---  

# 🥉 **Endpoint’in Amacı**  

- Kullanıcı bir görsel yüklediğinde işlem hemen tamamlanmaz.  
- Textract → Lambda → S3 hattı zaman alır.  
- Frontend düzenli aralıklarla bu endpoint’i çağırarak:  
  
  ✔️ İşlem tamamlandı mı?    
  ✔️ Sonuç dosyası hazır mı?    
  ✔️ OCR + hamle doğrulama verileri mevcut mu?  
  
  sorularını öğrenir.  

Bu endpoint sonuç hazır ise JSON verisini döner, değilse “processing” döner.  

---  

# 🚀 **Çalışma Akışı**  

1. Kullanıcı skor kâğıdı fotoğrafı yükler.  
2. Fotoğraf S3’e yüklenir.  
3. S3 → Lambda tetiklenir.  
4. Lambda OCR + hamle düzeltme yapar.  
5. Sonucu `results/<id>.json` olarak S3’e kaydeder.  
6. Frontend periyodik istek yapar:  
   ```  
   /api/process?file=<id>  
   ```  
7. Endpoint sonuç dosyasını bulursa:  
   ```json  
   { "status": "done", "correctedMoves": [...], ... }  
   ```  
8. Eğer dosya yoksa:  
   ```json  
   { "status": "processing" }  
   ```  

---  

# 🧪 **Örnek Endpoint Implementasyonu**  

```ts  
import { NextResponse } from 'next/server';  
import { Storage } from 'aws-amplify';  
import { Amplify } from 'aws-amplify';  
import config from '@/lib/aws/amplify-config';  

// Amplify yapılandır  
Amplify.configure(config);  

export async function GET(req: Request) {  
  try {  
    const { searchParams } = new URL(req.url);  
    const fileId = searchParams.get("file");  

    if (!fileId) {  
      return NextResponse.json(  
        { status: "error", message: "file param is required" },   
        { status: 400 }  
      );  
    }  

    const resultKey = `results/${fileId}.json`;  

    try {  
      const resultUrl = await Storage.get(resultKey, { download: true });  

      const fileContent = await resultUrl.Body.text();  
      const data = JSON.parse(fileContent);  

      return NextResponse.json({  
        status: "done",  
        fileId,  
        ...data  
      });  
    } catch (err) {  
      return NextResponse.json({  
        status: "processing",  
        fileId,  
      });  
    }  

  } catch (error: any) {  
    console.error("Process API error:", error);  
    return NextResponse.json(  
      { status: "error", message: error.message },  
      { status: 500 }  
    );  
  }  
}  
```  

---  

# 🧳 **Dönen JSON Yapısı**  

### ✔️ İşlem halen sürüyorsa  

```json  
{  
  "status": "processing",  
  "fileId": "abcd1234"  
}  
```  

### ✔️ İşlem tamamlandıysa  

```json  
{  
  "status": "done",  
  "fileId": "abcd1234",  
  "originalMoves": [...],  
  "correctedMoves": [...],  
  "corrections": [...],  
  "stats": {  
    "total": 40,  
    "valid": 32,  
    "corrected": 8,  
    "invalid": 0  
  }  
}  
```  

---  

# 🔧 **Frontend'de Kullanım Örneği**  

```ts  
async function checkStatus(fileId) {  
  const res = await fetch(`/api/process?file=${fileId}`);  
  const data = await res.json();  

  if (data.status === "done") {  
    // PGN oluşturma zamanı  
  }  

  // henüz hazır değil → tekrar dene  
}  
```  

---  

# 🏑 Özet  

Bu endpoint, Chess2Pgn uygulamasındaki OCR → Validasyon → Sonuç üretim sürecinin durumunu kontrol eden kritik bir API nokt asıdır.  
S3 sonuç dosyasının varlığına göre frontend’e “hazır” veya “işleniyor” yanıtını sağlar.
