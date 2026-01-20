# AV10 Tools & Scripts Dokümantasyonu

Bu dosya, proje içerisindeki özel araçların ve scriptlerin kullanım kılavuzunu içerir. Yeni araçlar eklendikçe bu dosya güncellenecektir.

---

## 1. Align Tool (Hizalama Aracı)

**Dosya Konumu:** `AV10_to_Unity_Tools/AV10toUnity_Align_Tool_Scripts/AlignTool.cs`

### Ne İşe Yarar?
Bu araç, Unity Editor içerisinde seçili nesnelerin transform (pozisyon, rotasyon, ölçek) değerlerini hızlıca birbirine hizalamak veya kopyalamak için kullanılır. Özellikle level design yaparken objeleri üst üste oturtmak veya aynı hizaya getirmek için işlemleri hızlandırır.

### Nasıl Kullanılır?
1. **Seçim Yapma:**
   Hierarchy veya Scene penceresinde `CTRL` tuşuna basılı tutarak **en az iki** obje seçin.
   - **Hedef (Referans) Obje:** Seçilen diğer (aktif olmayan) objelerden ilki referans alınır.
   - **İşlem Yapılacak (Kaynak) Obje:** En son seçtiğiniz (Unity Inspector'da "Active" olarak görünen) objedir. Değerleri değişecek olan budur.

2. **İşlemi Uygulama:**
   Üst menü çubuğundaki **Align** menüsünü kullanabilir veya aşağıdaki kısayollardan yararlanabilirsiniz.

### Özellikler ve Kısayollar
| Özellik | Menü Yolu | Kısayol | Açıklama |
| :--- | :--- | :--- | :--- |
| **Align Position** | `Align > Align Position` | `Ctrl + Alt + P` | Aktif objenin **pozisyonunu** hedef objeyle aynı yapar. |
| **Align Rotation** | `Align > Align Rotation` | `Ctrl + Alt + R` | Aktif objenin **rotasyonunu** (yönünü) hedef objeyle aynı yapar. |
| **Align Position & Rotation** | `Align > Align Position & Rotation` | `Ctrl + Alt + A` | Hem **pozisyon** hem de **rotasyonu** eşitler. |
| **Copy Full Transform** | `Align > Copy Full Transform` | `Ctrl + Alt + F` | **Pozisyon, rotasyon ve scale (ölçek)** değerlerinin tamamını kopyalar. |

---

## 2. Animator Controller Manager

**Dosya Konumu:** `AV10toUnity_Animator_Controller/AnimatorControllerManager.cs`

### Ne İşe Yarar?
Karakterin temel hareket ve saldırı (kombo) animasyon durumlarını yöneten bir kontrolcüdür. Klavye girdilerine (WASD ve Space) yanıt vererek Animator bileşeni üzerindeki parametreleri otomatik olarak günceller.

### Nasıl Kullanılır?

1. **Kurulum:**
   - `AnimatorControllerManager` scriptini karakterin bulunduğu GameObject'e sürükleyip bırakın.
   - Nesnede bir **Animator** bileşeni (Component) olduğundan emin olun; yoksa script hata verir.
   - Animator Controller'ınızda aşağıdaki parametrelerin tanımlı olduğundan emin olun (Script otomatik kontrol eder ve eksikse uyarır):
     - **Trigger:** `combo_trigger`, `wait_trigger`, `run_trigger`
     - **Bool:** `combo_bool`, `wait_bool`, `run_bool`

2. **Kontroller:**
   - **Yürüme/Koşma (WASD):** W, A, S veya D tuşlarına basıldığında `Run` durumuna geçer.
   - **Kombo Saldırı (Space - Basılı Tutma):** Space tuşuna basılı tutulduğunda kombo zincirini başlatır (`combo_01` -> `combo_07`).
   - **Kombo Sıfırlama (Space - Bırakma):** Space tuşu bırakıldığında kombo sonlanır ve karakter duruma göre `Wait` veya `Run` haline döner.

3. **Inspector Özellikleri:**
   - **Animator Settings:** Kontrol edilen animatörü gösterir.
   - **Runtime Info:** Oyun çalışırken (Play Mode) karakterin anlık durumunu (Wait, Run, Combo), basılan tuşları ve kombo sırasını renkli etiketlerle gösterir.
   - **Force Reset Combo:** Test sırasında takılan bir komboyu manuel olarak sıfırlamak için kullanılır.

---

## 3. Auto Material Assigner (Otomatik Materyal Atayıcı)

**Dosya Konumu:** `AV10toUnity_Auto_Material_Assigner_Tool_Scripts/Editor/AutoMaterialAssigner.cs`

### Ne İşe Yarar?
Bir klasördeki FBX modellerine, aynı klasörde (veya alt klasörlerde) bulunan materyalleri otomatik olarak tanımlar. İsim benzerliğine (kelime eşleşmesine) bakarak modeli en uygun materyalle eşleştirir.

### Nasıl Kullanılır?

1. **Aracı Açma:**
   - Üst menüden `Tools > AV10 Auto Material Assigner` yolunu izleyerek pencereyi açın.

2. **Klasör Seçimi:**
   - Pencerede **Klasör Seç** butonuna tıklayın ve modellerin ile materyallerin bulunduğu klasörü seçin (Örneğin `Assets/Models/Forest`).
   - Varsayılan olarak tüm `Assets` klasörü üzerinde işlem yapılabilir ama spesifik bir klasör seçmeniz önerilir.

3. **İşlemi Başlatma:**
   - **Başlat** butonuna basın.
   - Araç, FBX dosya isimleri ile Material dosya isimlerini karşılaştırır. En çok ortak kelimeye sahip olan materyali FBX'in Mesh Renderer bileşenine atar.

4. **Sonuçları İzleme:**
   - İşlem bittiğinde pencerenin alt kısmındaki **Log** bölümünde hangi FBX'e hangi Materyalin atandığı listelenir.

---

## 4. Collider Copy Tool (Collider Kopyalama Aracı)

**Dosya Konumu:** `AV10toUnity_Collider_Copy_Tool_Scripts/ColliderCopyTool.cs` & `ColliderCopyToolAdvanced.cs`

Bu araç setinde iki farklı mod bulunur: **Standart** ve **Gelişmiş (Advanced)**.

### A. Standart Collider Copy Tool
**Kullanım:** `Tools > AV10 Collider Copy Tool`
Basit ve hızlı bir şekilde tek bir objeden diğerine collider kopyalamak için kullanılır.

#### Özellikler:
- **Kaynak ve Hedef Seçimi:** Bir objeden diğerine collider bileşenlerini (Box, Sphere, Capsule, Mesh, Wheel) özellikleriyle birlikte kopyalar.
- **Seçimli Kopyalama:** Kaynak objede bulunan tüm collider'lar listelenir, istediklerinizi tikleyerek seçebilirsiniz.
- **Görselleştirme:** Collider tiplerini ikonlarla gösterir ve boyutlarını bar ile görselleştirir.
- **Kopyala + Sil:** Kopyalama işleminden sonra kaynak objeden collider'ları silme seçeneği sunar.

### B. Advanced Collider Copy Tool
**Kullanım:** `Tools > AV10 Advanced Collider Copy Tool`
Çoklu (Batch) işlemler ve detaylı filtreleme gerektiren durumlar için kullanılır.

#### Özellikler:
1. **Batch İşlemler:**
   - Birden fazla kaynak objeden, birden fazla hedef objeye aynı anda kopyalama yapabilir.
   - **Smart Copy:** Hedef objelerdeki eski collider'ları temizleyip yenilerini ekler.

2. **Filtreleme:**
   - **Trigger:** Sadece Trigger olanları veya olmayanları kopyala.
   - **Boyut:** Belirli bir boyut aralığındaki (Min-Max) collider'ları kopyala.

3. **Gelişmiş Ayarlar:**
   - **Physics Material:** Fizik materyallerini kopyalamayı açıp kapatabilirsiniz.
   - **Hierarchy:** Çocuk objelerdeki (child) collider'ları da işleme dahil edebilirsiniz.
   - **Preset Sistemi:** Sık kullandığınız ayarları "Preset" olarak kaydedip sonradan tek tıkla yükleyebilirsiniz.
   - **Analiz:** İşlem öncesi kaç objenin etkileneceğini raporlar.

---

## 5. DDS to PNG Converter v4 (DDS Dönüştürücü)

**Dosya Konumu:** `AV10toUnity_DDSToPNGConverter/Editor/DDSToPNGConverter_v4.cs`

### Ne İşe Yarar?
Projedeki `.dds` uzantılı doku dosyalarını Unity'nin daha rahat kullandığı `.png` formatına dönüştürür. Ayrıca dönüştürülen her doku için otomatik olarak bir **Material** oluşturur ve dokuyu atar.

### Nasıl Kullanılır?

1. **Aracı Açma:**
   - Üst menüden `Tools > AV10 DDS to PNG Converter v4 (Enhanced)` yolunu izleyin.

2. **Ayarlar:**
   - **Kaynak Klasör:** DDS dosyalarının olduğu klasörü seçin (Alt klasörler de dahil edilir).
   - **Hedef Klasör:** PNG'lerin ve materyallerin kaydedileceği Unity Assets klasörünü seçin.
   - **Material Shader:** Oluşturulacak materyallerin kullanacağı shader'ı seçin (Varsayılan: Standard).
   - **Unity Native Fallback:** Eğer aracın kendi okuyucusu DDS'i çözemezse, Unity'nin kendi import sistemini kullanarak dönüştürmeyi dener. (Genelde açık kalmalıdır).

3. **İşlemi Başlatma:**
   - **Dönüştürmeyi Başlat** butonuna basın.
   - Araç tüm klasörü tarayarak uygun formatlı (DXT1, DXT5, RGBA32 vb.) DDS dosyalarını PNG'ye çevirir.
   - Her doku için `Materials` isimli bir alt klasör oluşturup içine Material dosyasını kaydeder.

4. **Raporlama:**
   - İşlem sırasında veya sonunda kaç dosyanın başarılı/başarısız olduğu gösterilir.
   - **Format İstatistikleri:** Hangi formatta kaç dosya olduğunu görebilirsiniz.
   - **Başarısız Dosyalar:** Dönüştürülemeyen dosyaların nedenlerini (Bozuk dosya, desteklenmeyen format vb.) listeler.

---

## 6. FBX Animation Renamer (FBX Animasyon İsimlendirici)

**Dosya Konumu:** `AV10toUnity_FBXAnimationRenamer/Editor/FBXAnimationRenamer.cs`

### Ne İşe Yarar?
FBX dosyalarının içinde gömülü olan animasyon kliplerinin (Animation Clip) ismini, FBX dosyasının kendi ismiyle değiştirir. Genellikle "Take 001" veya "mixamo.com" gibi jenerik isimlerle gelen animasyonları düzeltmek için kullanılır.

### Nasıl Kullanılır?

1. **Aracı Açma:**
   - Üst menüden `Tools > AV10 FBX Animation Renamer` yolunu izleyin.

2. **Klasör Seçimi:**
   - **Asset Path:** İşlem yapılacak klasör yolunu girin veya **Select Folder** butonuyla seçin.

3. **İşlemi Başlatma:**
   - **Rename FBX Animations** butonuna basın.
   - Araç, seçilen klasördeki (ve alt klasörlerdeki) tüm FBX dosyalarını tarar.
   - Her FBX'in import ayarlarına girip, içindeki animasyon klibinin adını dosya adıyla aynı yapar (Örn: `Attack01.fbx` içindeki klip adı `Attack01` olur).
   - Dosyayı kaydedip "Reimport" eder.

---

## 7. Map Tools (Harita Araçları)

Bu araçlar, AV10 formatındaki harita verilerini Unity Terrain sistemine aktarmak ve düzenlemek için kullanılır. `AV10toUnity_Map_Tool_Scripts` klasörü altında bulunurlar.

### 7.1. AV10 Map Cube Referance

**Dosya Konumu:** `AV10toUnity_Map_Tool_Scripts/AV10toUnity_AV10MapBuildsCube_Referance_Skript_File/AV10MapCubeReferance.cs`

**Ne İşe Yarar?**
Harita üzerindeki objelerin konumlarını doğrulamak için, `areadata.txt` dosyasındaki verileri kullanarak Unity Terrain üzerinde basit küpler (Cube) oluşturur. Bu sayede objelerin yerleşimi hızlıca önizlenebilir.

**Kullanım:**
1. `Tools > AV10 Map Cube Referance` menüsünü açın.
2. **Target Terrain:** Küplerin yerleştirileceği Terrain'i seçin.
3. **Map Folder Path:** `areadata.txt` dosyalarının olduğu klasörü seçin.
4. **Import All Objects** butonuna basarak küpleri oluşturun.

### 7.2. AV10 Map Builds Importer

**Dosya Konumu:** `AV10toUnity_Map_Tool_Scripts/AV10toUnity_AV10MapBuildsImporter_Skript_File/AV10MapBuildsImporter.cs`

**Ne İşe Yarar?**
Haritadaki binaları, ağaçları ve diğer objeleri Unity ortamına aktarır. `areadata.txt` (konum) ve `.prd/.prt/.prb` (özellik) dosyalarını okuyarak doğru modelleri (FBX/Prefab) bulur ve sahneye yerleştirir.

**Özellikler:**
*   **Property Okuma:** Obje tiplerini ve model isimlerini mülk dosyalarından çeker.
*   **Model Eşleştirme:** Projedeki FBX veya Prefab dosyalarını isme göre arayıp eşleştirir.
*   **Ağaç Düzeltme:** Ağaç modelleri için özel rotasyon (-90 X) ve scale ayarları yapar.
*   **Ground Snapping:** Objeleri terrain yüksekliğine otomatik oturtur.

**Kullanım:**
1. `Tools > AV10 Map Builds Importer` menüsünü açın.
2. Terrain, Map Folder (areadata), Property Folder (prd/prt) ve Model Folder yollarını belirtin.
3. Ayarları (Flip Z, Fix Tree Rotation vb.) kontrol edin.
4. **Import All Objects** ile işlemi başlatın.

### 7.3. AV10 Terrain Edge Fixer
**Dosya Konumu:** `AV10toUnity_Map_Tool_Scripts/AV10toUnity_AV10TerrainEdgeFixer_Skript_File/AV10TerrainEdgeFixer.cs`

**Ne İşe Yarar?**
Yan yana duran Terrain parçalarının birleşim yerlerindeki yükseklik (Heightmap) ve doku (Alphamap) farklarını gidererek pürüzsüz bir geçiş sağlar.

**Kullanım:**
1. `Tools > AV10 Terrain Edge Fixer` menüsünü açın.
2. Sahnede düzeltmek istediğiniz Terrain'leri seçip **Get Selected Terrains** deyin.
3. **Blend Distance** gibi ayarları yapın.
4. **Fix Terrain Edges** butonuna basın.

### 7.4. AV10 Terrain Layer Transfer
**Dosya Konumu:** `AV10toUnity_Map_Tool_Scripts/AV10toUnity_AV10TerrainLayerTransfer_Skript_File/AV10TerrainLayerTransferTool.cs`

**Ne İşe Yarar?**
Bir Terrain'deki doku katmanlarını (Terrain Layers) diğer Terrain'lere kopyalar. Çoklu terrain çalışılan sahnelerde doku tutarlılığını sağlamak için kullanılır.

**Kullanım:**
1. `Tools > AV10 Terrain Layer Transfer` menüsünü açın.
2. **Source Terrain:** Kaynak terrain'i seçin.
3. **Auto Detect Terrains** ile diğer terrain'leri listeye ekleyin.
4. **Transfer Layers to All Targets** butonuna basın.

### 7.5. AV10 Terrain Tile Importer
**Dosya Konumu:** `AV10toUnity_Map_Tool_Scripts/AV10toUnity_AV10TerrainTileImporter_Skript_File/AV10TerrainTileImporter.cs`

**Ne İşe Yarar?**
`tile.raw` dosyalarındaki ham veriyi kullanarak Terrain üzerindeki doku boyamalarını (Splatmap) oluşturur. `TextureSet.txt` dosyasını referans alarak hangi ID'nin hangi dokuya karşılık geldiğini belirler.

**Özellikler:**
*   **Batch Processing:** Klasör yapısına göre (örn: `003003`) birden fazla harita parçasını sırayla işleyebilir.
*   **Otomatik Layer Oluşturma:** Kullanılan dokular için otomatik TerrainLayer varlıkları oluşturur.
*   **Offset Ayarı:** Kaplamaları kaydırmak için X/Z offset desteği sunar.

**Kullanım:**
1. `Tools > AV10 Terrain Tile Importer` menüsünü açın.
2. **Batch Processing Mode** seçeneğini işaretleyin (çoklu işlem için).
3. **Map Base Directory:** Harita parçalarının olduğu ana klasörü seçin.
4. **AV10 Work Textures Folder:** Dokuların bulunduğu klasörü seçin.
5. **Process All Terrains** diyerek işlemi başlatın.

---

## 8. Material Generator (Materyal Oluşturucu)

**Dosya Konumu:** `AV10toUnity_Material_Generator/MaterialGenerator.cs`

### Ne İşe Yarar?
Seçilen bir ana klasörün altındaki tüm klasörleri tarar ve ismi belirlediğiniz kriterle (Varsayılan: "Material") uyuşan klasörleri bulur. Bu "Material" klasörlerinin **bir üst dizininde** bulunan Texture dosyaları için otomatik olarak Materyal oluşturur ve bu materyalleri "Material" klasörünün içine kaydeder.

Örneğin:
`Model/TextureA.png`
`Model/Material/` (Materyal buraya `TextureA.mat` olarak kaydedilir)

### Özellikler
*   **Toplu İşlem:** Ana klasör altındaki yüzlerce alt klasörü tek seferde tarayabilir.
*   **Shader Seçimi:** Oluşturulacak materyallerin hangi shader'ı kullanacağını seçebilirsiniz.
*   **Akıllı Kontrol:** Eğer materyal zaten varsa tekrar oluşturmaz, atlar.
*   **Otomatik Eşleştirme:** Texture ismini materyal ismi olarak kullanır.

### Nasıl Kullanılır?

1. **Aracı Açma:**
   - Üst menüden `Tools > AV10 Material Generator` yolunu izleyin.

2. **Ayarlar:**
   - **Seçilen Klasör:** İşlem yapılacak ana klasörü seçin (Örn: `Assets/MyModels`).
   - **Aranacak Klasör Adı:** Hedef klasör adını girin (Varsayılan: `Material`).
   - **Shader Seç:** Materyallerde kullanılacak Shader'ı seçin (Örn: `Standard` veya `Universal Render Pipeline/Lit`).

3. **İşlem Adımları:**
   - **Klasörleri Ara** butonuna basın. Araç, kriterlere uyan klasörleri listeleyecektir.
   - Listeyi kontrol ettikten sonra **Materyalleri Oluştur** butonuna basın.
   - Araç, her texture için bir materyal oluşturup ilgili klasöre kaydedecektir.

---

## 9. Material Tools (Ek Materyal Araçları)

Bu araçlar `AV10toUnity_Material_Tool_Scripts` klasörü altında bulunur ve materyal yönetimi için ek fonksiyonlar sağlar.

### 9.1. AV10 Batch Extract Materials

**Dosya Konumu:** `AV10toUnity_Material_Tool_Scripts/AV10BatchExtractMaterials_TOOL_AV10/AV10BatchExtractMaterials.cs`

**Ne İşe Yarar?**
FBX modellerinin içine gömülü olan materyalleri toplu halde dışarı çıkartmak (Extract) veya mevcut materyallerle eşleştirmek (Remap) için kullanılır. Özellikle birden fazla modelin aynı materyalleri paylaştığı durumlarda hafıza optimizasyonu sağlar.

**Özellikler:**
*   **Toplu Extract:** Seçilen modellerin materyallerini bir klasöre çıkartır.
*   **Remap Özelliği:** Eğer materyal daha önce çıkartılmışsa, yeniden çıkartmak yerine mevcut olana bağlar (Duplicate önleme).
*   **Extract Modları:** Extract, Remap veya Ignore seçenekleri.

**Kullanım:**
1. `Tools > AV10 Batch Extract Materials` menüsünü açın.
2. İşlem yapmak istediğiniz modelleri sürükleyip bırakın veya seçin.
3. Çıkartma klasörünü belirleyin.
4. **Extract** diyerek işlemi başlatın.

### 9.2. AV10 Texture to Material Converter

**Dosya Konumu:** `AV10toUnity_Material_Tool_Scripts/AV10TextureToMaterialConverter_TOOL_AV10/AV10TextureToMaterialConverter.cs`

**Ne İşe Yarar?**
Belirtilen bir texture klasöründeki resimlerden (PNG/JPG) otomatik olarak Unity Material oluşturur. Basit ve düz bir dönüştürücüdür.

**Kullanım:**
1. `Tools > AV10 Texture to Material Converter - AV10` menüsünü açın.
2. **Texture Folder:** Texture'ların olduğu klasör (Örn: `Assets/Textures`).
3. **Material Folder:** Materyallerin kaydedileceği klasör (Örn: `Assets/Materials`).
4. **Default Shader:** Kullanılacak shader'ı seçin.
5. **Generate Materials** butonuna basın.

---

## 10. Mesh Edit Remastered

**Dosya Konumu:** `AV10toUnity_MeshEditRemastered/Assets/Editor/AV10MeshColliderEditorTool.cs`

### Ne İşe Yarar?
Unity editörü içinde Mesh Collider'a sahip nesnelerin vertexlerini (köşe noktalarını) doğrudan düzenlemenize olanak sağlar. Ekstra bir modelleme yazılımına (Blender vb.) gitmeden basit mesh düzenlemeleri yapabilirsiniz.

### Özellikler
*   **Canlı Düzenleme:** Scene görünümünde vertexleri seçip taşıyabilirsiniz.
*   **Çoklu Seçim:** `Ctrl` tuşu ile birden fazla vertex seçebilirsiniz.
*   **Extrude:** Seçili vertexlerden yeni yüzeyler (quad) uzatabilirsiniz.
*   **Wireframe:** Mesh yapısını daha net görmek için tel kafes görünümü.
*   **Kaydetme:** Yaptığınız değişiklikleri yeni bir Mesh asset'i olarak projeye kaydedebilirsiniz.
*   **Geri Alma (Undo):** Unity'nin Undo sistemiyle entegre çalışır.

### Nasıl Kullanılır?

1. **Hazırlık:**
   - Sahnede `MeshCollider` bileşeni olan bir obje seçin.

2. **Aracı Aktif Etme:**
   - Unity editörünün sol üst köşesindeki Toolbar panelinde özel bir "MC Edit" butonu belirecektir (Veya `Y` gibi bir kısayol atandıysa o tuşla).
   - Bu butona basarak editör moduna geçin.

3. **Düzenleme:**
   - **Seçim:** Mouse ile vertexlerin üzerindeki noktalara tıklayın. `Ctrl` basılı tutarak çoklu seçim yapın.
   - **Hareket:** "Seçimi Kilitle (Taşı)" kutucuğunu işaretleyin veya ekrandaki Gizmoyu kullanarak noktaları taşıyın.
   - **Extrude:** Seçili vertex varken paneldeki "Yeni Vertex Oluştur" butonuna basın.

4. **Kaydetme:**
   - İşiniz bittiğinde sol üstteki panelden **Kaydet** butonuna basın. Yeni mesh dosyasının nereye kaydedileceğini seçin.

---

## 11. Mesh Collider Extractor

**Dosya Konumu:** `AV10toUnity_Mesh_Collider_Extractor_Tool_Scripts/AV10MeshColliderExtractor.cs`

### Ne İşe Yarar?
Karmaşık bir Mesh Collider'dan belirli parçaları kesip alarak yeni bir Mesh ve GameObject oluşturmanızı sağlar. Özellikle büyük harita parçalarından gereksiz kısımları temizlemek veya belirli bölgeleri (duvar, zemin) ayırmak için idealdir.

### Özellikler
*   **Boyama ile Seçim (Painting):** Scene view üzerinde fırça ile boyayarak üçgenleri (triangle) seçebilirsiniz.
*   **Yükseklik Seçimi:** Belirli bir yükseklik aralığındaki (Min-Max Y) yüzeyleri otomatik seçebilirsiniz.
*   **Görselleştirme:** Seçili alanların kenarlarını renkli olarak gösterir (Açık kenarlar turuncu, kapalı alanlar yeşil).
*   **Otomatik Extract:** Seçilen alanı yeni bir Mesh asset'i olarak kaydeder ve sahneye yeni bir obje olarak ekler.

### Nasıl Kullanılır?

1. **Aracı Açma:**
   - Üst menüden `Tools > AV10 Mesh Collider Extractor` yolunu izleyin.

2. **Kaynak Seçimi:**
   - **Source Mesh Collider:** İşlem yapmak istediğiniz objeyi buraya sürükleyin.

3. **Seçim Yapma:**
   - **Enable Painting Mode** butonuna basın.
   - Scene view üzerinde **Sol Tık** ile boyayarak seçim yapın.
   - **Ctrl + Sağ Tık** ile seçimi silebilirsiniz.
   - **Alt + Mouse Tekerleği** ile fırça boyutunu ayarlayabilirsiniz.
   - Alternatif olarak **Select by Height** butonunu kullanarak yükseklik bazlı seçim yapabilirsiniz.

4. **Dışarı Aktarma (Extract):**
   - **Extract Selected Parts** butonuna basın.
   - Araç, seçili kısımlardan yeni bir Mesh oluşturacak ve `[ObjeAdi]_ExtractedMesh` adıyla kaydedecektir.

---

## 12. Mesh Collider Transfer

**Dosya Konumu:** `AV10toUnity_Mesh_Collider_Transfer_Tool_Scripts/AV10MeshColliderTransfer.cs`

### Ne İşe Yarar?
Bir GameObject'in altındaki (child) tüm `MeshCollider` bileşenlerini, seçilen ana (parent) nesneye taşır. Özellikle iç içe geçmiş çok sayıda parçadan oluşan modellerin collider'larını tek bir objede toplamak için kullanılır. Araç, taşıma sırasında collider'ın pozisyon, rotasyon ve ölçek (scale) değerlerini koruyacak şekilde Mesh verisini otomatik olarak dönüştürür.

### Özellikler
*   **Toplu İşlem:** Hiyerarşide birden fazla nesne seçip hepsini aynı anda işleyebilirsiniz.
*   **Transform Dönüşümü:** Alt objenin transform değerleri (Move, Rotate, Scale) ana objeye göre hesaplanıp, yeni Mesh verisine "bake" edilir (gömülür). Böylece collider'ın fiziksel konumu bozulmaz.
*   **Temizlik:** Taşınan collider'lar alt objelerden silinir, böylece gereksiz bileşen kalmaz.

### Nasıl Kullanılır?

1. **Aracı Açma:**
   - Üst menüden `Tools > AV10 Mesh Collider Transfer` yolunu izleyin.

2. **Seçim:**
   - Hierarchy panelinden işlem yapmak istediğiniz bir veya daha fazla GameObject'i seçin.

3. **İşlemi Başlatma:**
   - Açılan pencerede seçili nesnelerin listesini göreceksiniz.
   - **Transfer Mesh Colliders** butonuna basın.
   - Araç, alt objelerdeki collider'ları ana objeye "AddComponent" olarak ekler ve orijinal Mesh'i transforme ederek (baked) yeni bir mesh oluşturur.

---

## 13. Skinned Mesh To Collider Tool

**Dosya Konumu:** `AV10toUnity_Mesh_Tool_Scripts/AV10SkinnedMeshToCollider_TOOL_AV10/AV10SkinnedMeshToColliderTool.cs`

### Ne İşe Yarar?
Sahnedeki tüm `SkinnedMeshRenderer` (animasyonlu modeller) bileşenlerini bulur ve bunlara o anki duruşlarına uygun bir `MeshCollider` ekler. Normalde Skinned Mesh'ler standart Mesh Collider ile uyumlu değildir veya T-Pose duruşunda kalırlar. Bu araç, mesh'in o anki şeklini "bake" ederek (pişirerek) doğru collider şeklini oluşturur.

### Özellikler
*   **Scene Geneli Tarama:** Sahnede ne kadar animated mesh varsa hepsini bulur.
*   **Bake Mesh:** Skinned mesh'in animasyondan etkilenmiş son halini fiziksel mesh'e çevirir.
*   **Otomatik Ekleme/Güncelleme:** Eğer objede MeshCollider varsa günceller, yoksa yenisini ekler.

### Kullanım:
1. `Tools > AV10 Skinned Mesh To Collider Tool` menüsünü açın.
2. **Add Mesh Colliders** butonuna basın.
3. Araç, sahnedeki tüm uygun objeleri işler ve sonucu raporlar.

---

## 14. Mobile Controller System

Bu sistem, dokunmatik ekranlı mobil cihazlar (özellikle Android) için geliştirilmiş eksiksiz bir karakter kontrol çözümüdür. `AV10toUnity_MobileControllerSystem` klasörü altında bulunur.

### 14.1. Mobile Animator Controller
**Dosya:** `MobileAnimatorController.cs`

**Ne İşe Yarar?**
Karakterin animasyonlarını (koşma, bekleme, saldırı komboları), hareketini ve fiziksel etkileşimlerini yöneten ana beyindir. Joystick'ten gelen veriyi işleyip `CharacterController` üzerinden karakteri hareket ettirir.

**Özellikler:**
*   **Combo Sistemi:** Ardışık saldırı tuşlamalarını algılayarak combo zinciri (Combo 1 -> 2 -> 3 -> 4) oluşturur.
*   **Otomatik Rotasyon:** Karakter hareket ederken veya saldırı sırasında yumuşak bir şekilde hedefe döner (Smooth Rotation).
*   **Animasyon Entegrasyonu:** `Animator` bileşeni ile senkronize çalışır; hareket hızına göre animasyon parametrelerini günceller.
*   **State Machine:** Wait, Run, Combo gibi durumları yönetir.

### 14.2. Mobile Joystick
**Dosya:** `MobileJoystick.cs`

**Ne İşe Yarar?**
Sanal bir joystick (ekran üzeri analog) oluşturur. Kullanıcının parmak hareketlerini vektörel veriye (x, y) çevirir.

**Özellikler:**
*   **Dinamik Merkezleme:** Joystick bırakıldığında merkeze döner.
*   **Dead Zone:** Küçük, istenmeyen dokunmaları filtreler.
*   **Multi-touch Desteği:** Çoklu dokunmayı destekler (örn: aynı anda hem hareket edip hem kamera çevirme).

### 14.3. Third Person Camera
**Dosya:** `ThirdPersonCamera.cs`

**Ne İşe Yarar?**
Karakteri takip eden, dokunmatik ekran hareketleriyle (sürükleme) dönen ve iki parmakla (pinch) yakınlaşıp uzaklaşabilen gelişmiş bir kamera sistemidir.

**Özellikler:**
*   **Orbit Kontrolü:** Tek parmakla ekranı sürükleyerek kamerayı karakter etrafında döndürme.
*   **Zoom (Pinch):** İki parmakla yakınlaştırma/uzaklaştırma.
*   **Çarpışma Algılama (Collision):** Kamera duvarın içine girmez, karakterle arasına engel girdiğinde otomatik yakınlaşır.
*   **Yumuşatma (Smoothing):** Hareketler ve dönüşler yumuşatılarak (Damping) daha sinematik bir his verilir.
*   **UI Engelleme:** Joystick veya butonların olduğu alana dokunulduğunda kamera dönmesini engeller.

### Kullanım Kurulumu:
1. Sahnede bir **Canvas** oluşturun.
2. **Joystick** ve **Attack Button** prefabs/objelerini Canvas'a ekleyin.
3. Karakterinize `MobileAnimatorController` ve `CharacterController` ekleyin.
4. Main Camera'ya `ThirdPersonCamera` ekleyin ve Target olarak karakteri atayın.
5. Scriptlerdeki referansları (Joystick, Button, Camera vb.) Inspector üzerinden bağlayın.

### 14.4. Diğer Bileşenler
**Android Input Optimizer**
Mobil cihazlarda performansı artırmak için Multi-touch, VSync ve Frame Rate ayarlarını otomatik optimize eder. Ekran kararmasını (Sleep Timeout) engeller.

**Screen Orientation Manager**
Oyunun her zaman **Landscape (Yatay)** modda çalışmasını garanti eder. Cihaz döndürüldüğünde ekranın ters dönmesini (Auto Rotation) yönetir ve Portrait moda geçişi engeller.

**Mobile Attack Button**
Saldırı butonu için görsel (renk değişimi), sesli ve titreşimli (Haptic Feedback) geri bildirim sağlar. Çift tıklamayı (Double Tap) engelleme ve Multi-touch koruması özelliklerine sahiptir.

---

## 15. Object to PNG Exporter

**Dosya Konumu:** `AV10toUnity_Object_PNG_Exporter_Tool/AV10ObjectExporterTool.cs`

### Ne İşe Yarar?
Seçilen bir oyun objesinin (GameObject) veya proje dosyasının (Prefab/FBX) yüksek çözünürlüklü PNG resmini almanızı sağlar. Özellikle envanter ikonları (inventory icons), UI görselleri veya tanıtım materyalleri oluşturmak için kullanılır.

### Özellikler
*   **Esnek Kaynak:** Hem sahnedeki objeyi hem de Project penceresindeki bir Prefab'ı kaynak olarak kullanabilir.
*   **Kamera Seçenekleri:** İsterseniz sahnedeki "Main Camera"nın açısını ve arka planını (Skybox dahil) kullanabilir, isterseniz de araç kendi sanal kamerasıyla objeyi otomatik ortalayarak şeffaf (Transparent) arka planlı çekim yapabilir.
*   **Çözünürlük ve Format:** İstenilen genişlik ve yükseklikte (örn: 512x512), farklı bit derinliklerinde (8, 16, 24, 32 bit) çıktı alabilir.

### Kullanım:
1. `Tools > AV10 Object to PNG Exporter` menüsünü açın.
2. **Obje Seçimi:** Hierarchy veya Project panelinden render almak istediğiniz objeyi seçin.
3. **Ayarlar:**
   - **Genişlik/Yükseklik:** Resim boyutunu girin.
   - **Sahne Kamerasını Kullan:** İşaretlerseniz Game view'daki görüntüyü alır. İşaretlemezseniz objeyi izole edip şeffaf arka planla çeker.
4. **Dışa Aktar:** **PNG Olarak Dışa Aktar** butonuna basın ve kaydedilecek yeri seçin.

---

## 16. Pivot Tool (Pivot Changer)

**Dosya Konumu:** `AV10toUnity_Pivot_Tool_Scripts/AV10toUnity_PivotChanger_Skript_File.cs`

### Ne İşe Yarar?
3D modelleme programına (Blender, Max vb.) gitmeden, doğrudan Unity içinde bir objenin veya Prefab'ın Pivot noktasını (merkez noktasını) değiştirmenizi sağlar.

### Özellikler
*   **İki Farklı Mod:**
    *   **Otomatik Mod:** Prefab'ın içindeki ilk Child objeyi referans alarak pivot'u oraya taşır. Klasör seçerek **Toplu (Batch)** işlem yapabilir.
    *   **Manuel Mod:** Sahnedeki bir objeyi ve referans alınacak başka bir objeyi (veya vektör koordinatını) seçerek pivot'u oraya taşır.
*   **Akıllı Düzeltme:** Pivot değiştiğinde Mesh vertexlerini, Collider merkezlerini (Box, Sphere, Capsule) ve Child objelerin pozisyonlarını otomatik kaydırır. Böylece obje yerinde kalır, sadece pivot noktası değişir.
*   **Tema Desteği:** Editör penceresinin renklerini özelleştirebilirsiniz.

### Kullanım
1. `Tools > AV10 Pivot Changer Importer` menüsünü açın.
2. **Otomatik Mod (Toplu İşlem):**
   - "Otomatik Mod Kullan"ı seçin.
   - "Toplu İşlem"i işaretleyin.
   - İşlenecek prefabların olduğu klasörü seçin.
   - "Pivot'u Değiştir" butonuna basın. Araç, her prefabın içindeki ilk child objeyi bulup, ana objenin pivotunu o noktaya taşıyacaktır.
3. **Manuel Mod:**
   - "Otomatik Mod Kullan"ı kapatın.
   - "Hedef Obje"ye pivotu değişecek objeyi atayın.
   - "Referans Noktası"na pivotun taşınacağı objeyi (örn: geçici bir küp) atayın.
   - "Pivot'u Değiştir" butonuna basın.

---

## 17. Pixel Art Sharpener

**Dosya Konumu:** `AV10toUnity_PixelArtSharpener/Editor/PixelArtSharpener.cs`

### Ne İşe Yarar?
Bulanık veya yumuşatılmış (anti-aliased) Pixel Art görselleri analiz ederek, orijinal "keskin" (crisp) blok hallerine geri döndürmeye çalışır. Genellikle yanlış ölçeklenmiş veya filtrelenmiş ("Bilinear" filter uygulanmış) sprite'ları düzeltmek için kullanılır.

### Özellikler
*   **Otomatik Blok Algılama:** Görseldeki renk geçişlerini (gradients) analiz ederek, olması gereken orijinal piksel blok boyutunu (örn: 27x27 piksel bir blok = 1 oyun pikseli) tahmin eder.
*   **Yeniden Örnekleme (Resampling):** Resim boyutları blok boyutuyla tam uyuşmuyorsa, resmi en yakın "tam sayı" katına ölçekler.
*   **Keskinleştirme:** Her bloğun merkezindeki rengi alıp tüm bloğa yayarak, bulanık kenarları yok eder ve net bir Pixel Art görüntüsü oluşturur.

### Kullanım
1. `Tools > AV10 Pixel Art Sharpener` menüsünü açın.
2. **Kaynak Resim:** Düzeltmek istediğiniz Texture'ı sürükleyin.
3. **Ayarlar:**
   - **Otomatik Algıla:** Genelde açık bırakın. Araç piksel boyutunu bulacaktır.
   - **Manuel:** Eğer otomatik mod yanlış sonuç verirse kapatıp, genişlik ve yükseklik değerlerini elle girin.
4. **İşlem:**
   - **Analiz Et, Keskinleştir ve Kaydet** butonuna basın.
   - **Analiz Et, Keskinleştir ve Kaydet** butonuna basın.
   - Yeni dosya `[OrijinalIsim]_Sharpened.png` olarak kaydedilecektir.

---

## 18. Plane Neighbor Creator

**Dosya Konumu:** `AV10toUnity_Plane_Water_Tool_Scripts/AV10PlaneNeighborCreator.cs`

### Ne İşe Yarar?
Unity sahnesinde seçili bir Plane objesinin (örneğin su yüzeyi veya zemin) hemen yanına, hizalı kopyalarını oluşturmanızı sağlar. Sonsuz okyanus veya geniş zeminler oluştururken parçaları tek tek elle yerleştirmek yerine bu aracı kullanarak hızlıca büyütme yapabilirsiniz.

### Özellikler
*   **Scene View Arayüzü:** Seçili objenin etrafında (Kuzey, Güney, Doğu, Batı ve köşeler) butonlar çıkarır. Bu butonlara basarak o yöne yeni bir parça eklersiniz.
*   **Otomatik Hizalama:** Yeni parça, orijinal parçanın boyutuna ve rotasyonuna göre tam bitişiğine (veya belirlenen boşlukla) yerleşir.
*   **Özellik Kopyalama:** Orijinal parçanın materyalini ve scale değerlerini otomatik kopyalar.

### Kullanım
1. **Hazırlık:** Sahnede bir Plane objesi seçin (Su veya Zemin).
2. **Aracı Açma:** Üst menüden `GameObject > Create Neighbor Planes` yolunu izleyin.
3. **Ekleme:**
   - Scene View'da seçili objenin etrafında beliren "North", "South", "East", "West" gibi butonlara tıklayın.
   - Tıkladığınız yöne yeni bir kopya oluşturulacaktır.
4. **Ayarlar:**
   - Scene View'ın sağ üst köşesinde çıkan panelden **Spacing** (Parçalar arası boşluk) ayarını değiştirebilirsiniz.
   - **Match Size** ve **Match Material** seçenekleriyle kopyalama davranışını yönetebilirsiniz.

---

## 19. Skinned Mesh & Collider Tools

Bu bölüm, `AV10toUnity_Skinned_Mesh_Renderer_MeshRenderer_and_Collider_Tool_Scripts/Editor` klasöründeki üç aracı kapsar. Bu araçlar genellikle collider yönetimi ve animasyonlu meshleri statik meshlere çevirmek için kullanılır.

### 19.1. MeshCollider Convex Tool
**Dosya:** `AV10MeshColliderConvexTool.cs`

**Ne İşe Yarar?**
Seçili objelerin ve alt objelerinin `MeshCollider` bileşenlerindeki "Convex" ve "Is Trigger" özelliklerini topluca değiştirmenizi sağlar.

**Özellikler:**
*   **Toplu Düzenleme:** Yüzlerce objenin collider ayarını tek tıkla güncelleyebilirsiniz.
*   **Alt Obje Desteği (Recursive):** "Include Children" seçeneği ile hiyerarşinin derinliklerindeki colliderları da bulur.
*   **Hızlı Aksiyonlar:** Tümünü Convex Yap / Yapma gibi hazır butonlar sunar.

### 19.2. Mesh Collider Tool
**Dosya:** `AV10MeshColliderTool.cs`

**Ne İşe Yarar?**
Seçili objelerde `MeshRenderer` var ama `MeshCollider` yoksa, otomatik olarak `MeshCollider` ekler.

**Özellikler:**
*   **Otomatik Ekleme:** Objelerin Mesh'ini algılayıp collider'a atar.
*   **Değiştirme Modu:** Mevcut colliderları silip yenilerini ekleyebilir.
*   **Kaldırma:** Seçili objelerden MeshCollider'ları topluca silebilir.

### 19.3. SkinnedMesh to MeshRenderer Converter
**Dosya:** `AV10SkinnedMeshToMeshRendererTool.cs`

**Ne İşe Yarar?**
Animasyonlu karakterleri veya nesneleri (`SkinnedMeshRenderer`), animasyonsuz statik objelere (`MeshFilter` + `MeshRenderer`) dönüştürür. Özellikle heykeller, ölü karakterler veya optimizasyon amaçlı Level of Detail (LOD) modelleri oluşturmak için kullanışlıdır.

**Özellikler:**
*   **Bake Mesh:** O anki animasyon pozunu (Pose) dondurarak yeni bir mesh oluşturur.
*   **Orijinal Mesh:** İsterseniz animasyonsuz T-Pose halini de (Source Mesh) kullanabilirsiniz.
*   **Dönüştürme:** Materyalleri koruyarak bileşenleri değiştirir. SkinnedMeshRenderer'ı silebilir.

---

## 20. Texture to Terrain Layer Tool

**Dosya Konumu:** `AV10toUnity_Terrain_to_Terrain_Layer_Tool_Scripts/AVITextureToTerrainLayerTool.cs`

### Ne İşe Yarar?
Belirli bir klasördeki Texture dosyalarını topluca Unity'nin `TerrainLayer` (arazi boyama katmanı) formatına dönüştürür. Özellikle dışarıdan toplu olarak gelen harita kaplamalarını Unity Terrain sistemine hazırlamak için kullanılır.

### Özellikler
*   **Otomatik İsimlendirme:** Layer isimlerini, texture'ın bulunduğu klasör yapısına göre akıllıca belirler (Örn: `Map1_Grass01`).
*   **Toplu İşlem:** Seçilen klasör ve alt klasörlerindeki tüm resim dosyalarını (PNG, JPG, TGA vb.) tek seferde dönüştürür.
*   **Varsayılan Ayarlar:** Oluşturulan layer'ların Tiling (tekrarlama) değerini standart olarak (15, 15) ayarlar.

### Kullanım
1. `Tools > AV10 Texture to Terrain Layer Tool` menüsünü açın.
2. **Texture Klasörü:** Kaynak texture'ların olduğu klasörü seçin.
3. **Target Klasör:** Oluşacak `.terrainlayer` dosyalarının nereye kaydedileceğini seçin.
4. **Listeyi Yenile:** "Texture Listesini Yenile" butonuyla dosyaları ve oluşacak isimleri önizleyin.
5. **Oluştur:** "Terrain Layer'ları Oluştur" butonuna basarak işlemi tamamlayın.

---

## 21. Wall Creator Tool

**Dosya Konumu:** `AV10toUnity_Wall_Collider_Tool_Scripts/Editor/AV10WallColliderTool.cs`

### Ne İşe Yarar?
Unity Scene View üzerinde noktalar belirleyerek hızlıca duvar, çit veya bariyer oluşturmanızı sağlayan bir çizim aracıdır. Özellikle oyun haritalarında oyuncunun gidemeyeceği alanları (görünmez duvarlar) veya çevre duvarlarını çizmek için kullanılır.

### Özellikler
*   **Çizim Modu:** Scene View'da fare ile tıklayarak duvarın köşe noktalarını belirlersiniz.
*   **Mıknatıslama (Snapping):** Çizim yaparken mevcut noktalara veya belirli açılara (örn: 45 derece) kilitlenerek (Snap) düzgün duvarlar çizebilirsiniz.
*   **Simetri Modu:** Bir referans objeye göre simetrik duvarlar oluşturur (Ayna etkisi).
*   **Mesh Birleştirme:** Çizilen parçalar, tek bir GameObject ve Mesh altında birleştirilir.
*   **Asset Kaydetme:** Oluşan Mesh verisini proje dosyası olarak kaydeder, böylece sahne değişse bile mesh kaybolmaz.

### Kullanım
1. `Tools > AV10 Wall Creator Tool` menüsünü açın.
2. **Ayarlar:**
   - **Duvar Yüksekliği/Kalınlığı:** Duvarın boyutlarını girin.
   - **Nokta Mıknatıslama:** `Snap Distance` ile noktaları birbirine yapıştırma mesafesini ayarlayın.
3. **Çizim:**
   - "ÇİZİM MODUNU BAŞLAT" butonuna basın.
   - Scene View'da zemine tıklayarak noktalar koyun. Her tıklama yeni bir duvar parçası ekler.
   - **CTRL** tuşuna basılı tutarak açılı (45 derece) çizim yapabilirsiniz.
4. **Oluşturma:** İşiniz bittiğinde "OLUŞTUR" butonuna basın.

---

# AV10 Assets Documentation

Bu bölüm, `@AV10_to_Unity` kök dizinindeki varlık (Asset) klasörlerini ve içeriklerini açıklar.

## 1. Tree Assets (Ağaçlar)

**Klasör Konumu:** `AV10_to_Unity_Tree`

### İçerik Özeti
Bu klasör, oyun dünyasında kullanılacak çeşitli ağaç modellerini, dokularını ve hazır prefab'larını barındırır. İçerisinde mevsimsel varyasyonlar (sonbahar, kış) ve farklı ağaç türleri (Baobab, Beech, Pine vb.) bulunur.

### Klasör Yapısı
*   **Meshs:**
    *   `_WithPivots.asset`: Pivot noktaları düzeltilmiş, Unity'de kullanıma hazır `.asset` formatındaki mesh dosyalarıdır.
*   **Prefabs:**
    *   Sahneye sürükle-bırak yöntemiyle doğrudan kullanılabilen, Material ve Collider ayarları yapılmış hazır ağaç objeleridir.
    *   Örnekler: `b1_baobab_rt.prefab`, `n1_coloradobluespruce_rt_01.prefab`.
*   **Textures:**
    *   Ağaçların gövde (bark), yaprak (leaf) ve dal dokularını içerir.
*   **Kök Dizin (Root):**
    *   Orijinal `.fbx` model dosyaları burada bulunur.

### Önemli Notlar
*   **Pivot Düzeltmesi:** Birçok ağacın pivot noktası `Pivot Tool` kullanılarak "taban" (bottom) noktasına taşınmış ve `Meshs` klasörüne kaydedilmiştir. Sahneye yerleştirirken `Prefabs` klasöründekileri kullanmanız önerilir.
*   **İsimlendirme:**
    *   `b1_`: Genellikle büyük, yapraklı ağaçlar.
    *   `n1_`: İğne yapraklı veya kış temalı ağaçlar.
    *   `rt_`: "Runtime" veya "Realtime" (oyun içi kullanıma uygun) anlamına gelir.
    *   `winter`, `fall`: Mevsimsel varyasyonları belirtir.

## 2. Zone Assets (Bölge ve Zindanlar)

**Klasör Konumu:** `AV10_to_Unity_Zone`

### İçerik Özeti
Oyunun çevresel yapı taşlarını, binalarını, zindan parçalarını (Dungeon pieces) ve harita objelerini içeren kapsamlı bir klasördür. Şehirler, zindanlar ve özel bölgeler için gerekli tüm 3D modeller burada bulunur.

### Klasör Yapısı
Ana dizin, farklı bölge türlerine göre kategorize edilmiştir:
*   **dungeon:** Zindan haritaları için modeller (Örn: `devil_tower`, `spider_dungeon`, `monkey_dungeon`).
*   **defensewave / guild_battle:** Özel etkinlik haritaları için yapılar.
*   **a / b / c / n:** Genel harita yapıları (Köy binaları, duvarlar, köprüler vb.).

Her bir alt klasör (Örn: `dungeon/devil_tower`) genellikle şu standart yapıya sahiptir:
*   **Kök Dizin:** `.fbx` formatındaki ham 3D model dosyaları.
*   **Materials:** Modele ait Unity materyalleri.
*   **Textures:** Kaplama dosyaları.
*   **Prefabs:** Sahneye eklenmeye hazır, materyalleri atanmış ve ayarları yapılmış objeler.

### Kullanım İpuçları
*   Bir zindan veya şehir tasarlarken, ilgili klasör altındaki **Prefabs** klasörünü kullanın. FBX dosyaları yerine Prefab'ları kullanmak, materyallerin doğru görünmesini sağlar.
*   Bazı büyük yapılar (Örn: `deviltower_1f.fbx`) tek parça olabilirken, bazıları modüler parçalar (duvar, zemin, kapı) halindedir.

## 3. Ciconia Studio Shaders

**Klasör Konumu:** `Ciconia Studio`

### İçerik Özeti
Bu klasör, oyun içinde kullanılan özel shader'ları barındırır. Özellikle performansı optimize edilmiş ve farklı render modlarını destekleyen "Built-in" shader setlerini içerir.

### Shader Listesi
`Ciconia Studio/Shaders/Standard Shaders/BuiltIn` altında bulunan shaderlar şunlardır:

*   **Lite (Hafif) Versiyonlar:** Mobil ve düşük sistemler için optimize edilmiş shaderlar.
    *   `CS_Lite Standard (Specular setup) Opaque`: Şeffaf olmayan katı objeler için.
    *   `CS_Lite Standard (Specular setup) Cutout`: Maskeleme (Alpha Clip) gerektiren objeler için (yaprak, Izgara vb.).
    *   `CS_Lite Standard (Specular setup) Transparent`: Yarı saydam (Cam, su vb.) objeler için.

*   **Standard Versiyonlar:** Daha yüksek görsel kalite sunan shaderlar.
    *   `CS_Standard (Specular setup) Opaque`
    *   `CS_Standard (Specular setup) Cutout`
    *   `CS_Standard (Specular setup) Transparent`

### Kullanım İpuçları
*   `Specular setup` kullanırlar, yani yansıma ve parlaklık ayarları için Specular haritasına ihtiyaç duyarlar.
*   "Opaque", "Cutout" ve "Transparent" versiyonları, Unity'nin standart Rendering Mode mantığıyla aynı çalışır.
*   Performansın kritik olduğu sahnelerde (veya mobilde) `CS_Lite` versiyonlarını tercih edin.

---

**Tebrikler!**
`@AV10_to_Unity_Tools` klasöründeki tüm araçlar başarıyla dokümante edilmiştir.






















