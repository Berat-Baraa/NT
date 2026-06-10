Talon UAV Keypoint Validator & Refinement Tool
🇹🇷 [TR] KULLANIM VE KURULUM KILAVUZU
Bu klasör, Talon İHA (UAV) 2D anahtar noktalarını manual olarak düzenlemek, doğrulamak ve 3D optimizasyon çalıştırmak için tasarlanmış görsel arayüz araçlarını içerir. Bu rehber, sistemi bilgisayarınızda sıfırdan kurup çalıştırmanız için gerekli tüm adımları içerir.

📂 Dosya ve Klasör Yapısı
talon_dataset/
1-Editoru_Calistir.bat (Arayüzü açan başlatıcı dosya)
2-Gorselleri_Ciz.bat (Noktaları resimlere çizen başlatıcı dosya)
keypoint_editor.py (Editör kaynak kodu)
draw_keypoints.py (Çizici kaynak kodu)
README.md (Bu kılavuz dosyası)
.gitignore (Gereksiz dosyaların GitHub'a yüklenmesini önleyen ayar)
dataset/ (Fotoğrafların ve JSON dosyalarının yerleştirileceği boş klasör)
🛠️ ADIM 1: Python'ı Sıfırdan Kurmak ve Hazırlık
Bilgisayarınızda Python yüklü değilse şu adımları takip edin:

Python İndirme:

Tarayıcınızdan python.org/downloads adresine gidin.
Sarı renkli "Download Python 3.12" (veya en güncel sürüm) butonuna tıklayıp yükleyiciyi indirin.
Python Kurulum Ayarları (ÇOK ÖNEMLİ):

İndirdiğiniz .exe uzantılı dosyayı çalıştırın.
Kurulum ekranının en altında bulunan "Add python.exe to PATH" seçeneğinin yanındaki kutucuğu MUTLAKA işaretleyin. (Eğer bu kutucuğu işaretlemezseniz komutlar çalışmaz ve hata alırsınız).
En üstteki "Install Now" seçeneğine tıklayarak kurulumu tamamlayın.
Kurulum Kontrolü:

Windows arama çubuğuna cmd yazıp Komut İstemi'ni (Command Prompt) açın.
Siyah ekrana python --version yazıp Enter'a basın. Python 3.12.x yazısını görüyorsanız kurulum başarıyla tamamlanmıştır.
Pillow Kütüphanesinin Kurulması:

Komut istemi (CMD) ekranına şu kodu yazıp Enter tuşuna basın:
pip install Pillow
Kurulum hata vermeden tamamlandıysa sisteminiz hazır demektir.
📁 ADIM 2: Drive Veri Setini Klasöre Yerleştirme
Google Drive üzerinden size iletilen 5000 fotoluk zip dosyasını bilgisayarınıza indirin.
Zip dosyasının içerisindeki tüm görselleri (.png) ve telemetry verilerini içeren .json dosyalarını kopyalayın.
Bu klasörün içindeki dataset isimli boş klasörün içine doğrudan yapıştırın.
Not: Klasörün içinde talon_0001.png, talon_0001.json gibi dosyalar yan yana bulunmalıdır.
🚀 ADIM 3: Arayüzü (GUI) Çalıştırma ve Kullanma
1. Arayüzü Başlatma
Klasördeki 1-Editoru_Calistir.bat dosyasına çift tıklayın. Otomatik olarak görsel arayüz ekrana gelecektir.
Sol taraftaki listeden istediğiniz resme tıklayarak yükleyin.
2. Kısayollar ve Kontroller
Zoom (Yakınlaşma / Uzaklaşma): Fare tekerleğini (Scroll Wheel) ileri-geri kaydırarak imlecinizin durduğu yere yakınlaşabilirsiniz.
Pan (Kaydırma): Fareye Sağ Tık yapıp basılı tutarak resmi sürükleyebilirsiniz.
Noktaları Düzenleme: Fareye Sol Tık yapıp basılı tutarak noktaları İHA üzerindeki doğru konuma sürükleyin.
Noktaları Silme / Gizleme: Fotoğrafta görünmeyen (örneğin arka tarafta kalan kanat ucu veya kuyruk) noktaların üzerine Çift Tıklayın (Double-Click). Nokta kırmızı kesikli bir daireye dönüşerek pasifleşir ve çizgisini gizler. Tekrar çift tıklayarak aktif edebilirsiniz.
Nokta Boyutunu Ayarlama: Alt bardaki "Dot Size" kaydırıcısından noktaların boyutunu (örneğin 1 veya 2 piksel gibi) ayarlayabilirsiniz. Boyut her fotoğrafa özel kaydedilir.
Kaydetme: Düzenlemeler bittiğinde sağ alttaki Verify & Save Frame butonuna basın. Görselin solundaki listede [✓] işareti çıkacaktır.
3D Optimizasyonu Çalıştırma: Tüm manuel düzenlemelerinizi bitirip kaydettikten sonra sağ alttaki Run 3D Optimization butonuna basın. Bu işlem İHA'nın 3 boyutlu modelini otomatik olarak günceller ve optimize eder.
🎨 ADIM 4: Anahtar Noktaları Görsellere Çizdirme
Editördeki işiniz bittiğinde 2-Gorselleri_Ciz.bat dosyasına çift tıklayın.
Noktaların çizildiği nihai görseller dataset_annotated klasörüne kaydedilecektir.
📦 ADIM 5: Verileri Geri Gönderme
İşlemleri tamamladıktan sonra, sadece üzerinde değişiklik yaptığınız dataset klasörünü zipleleyin (örn: dataset_guncel.zip) ve Drive'a yükleyin.
🇬🇧 [EN] INSTALLATION & USER GUIDE
This folder contains professional GUI tools designed to manually edit, validate, and run 3D optimization for Talon UAV 2D keypoints. This guide covers all the steps required to install and run the system on your computer.

📂 Folder and Directory Structure
talon_dataset/
1-Editoru_Calistir.bat (Launcher to open the Editor GUI)
2-Gorselleri_Ciz.bat (Launcher to draw keypoints onto images)
keypoint_editor.py (Editor source code)
draw_keypoints.py (Drawer source code)
README.md (This guide)
.gitignore (Config that prevents large dataset files from being pushed to Git)
dataset/ (Folder where you will place your screenshots and JSON files)
🛠️ STEP 1: Installing Python and Preparing
If Python is not installed on your computer, please follow these steps:

Download Python:

Open your browser and go to python.org/downloads.
Click the yellow "Download Python 3.12" (or the latest version) button to download the installer.
Python Installation Settings (CRITICAL):

Run the downloaded .exe installer.
MUST CHECK the checkbox at the bottom that says "Add python.exe to PATH". (If you do not check this, commands will fail).
Click "Install Now" at the top to complete the installation.
Verify Installation:

Search for cmd in your Windows search bar and open the Command Prompt.
Type python --version and press Enter. If you see Python 3.12.x, Python is successfully configured!
Installing Pillow Library:

Type the following command in the Command Prompt (CMD) and press Enter:
pip install Pillow
Once it successfully completes without errors, your system is ready.
📁 STEP 2: Placing the Drive Dataset in the Folder
Download the dataset zip file shared with you via Google Drive.
Copy all screenshots (.png) and their telemetry data files (.json) inside the zip.
Paste them directly inside the empty dataset folder in this directory.
🚀 STEP 3: Running and Using the GUI
1. Launching the GUI
Double-click the 1-Editoru_Calistir.bat file in the folder. The graphical editor will open automatically.
Select and load any screenshot from the list on the left.
2. Editor Shortcuts and Controls
Zoom (In / Out): Scroll your mouse wheel forward/backward to zoom in/out relative to your cursor position.
Pan (Drag): Right-Click and drag to pan the image when zoomed in.
Editing Keypoints: Left-Click and drag keypoints to position them on the correct parts of the UAV.
Deleting / Hiding Keypoints: If a keypoint (like a wingtip or tail tip) is not visible in the photo, Double-Click on it. It will turn into a red dashed circle, and its skeleton lines will be hidden. Double-click again to restore it.
Adjusting Dot Size: Drag the "Dot Size" slider on the bottom bar to adjust the size of the keypoints (e.g. down to size 1 or 2). Dot size is saved individually for each photo.
Saving: Once done editing, click Verify & Save Frame on the bottom right. The frame name on the list will be marked with a [✓] prefix.
Running 3D Optimization: Once all manual edits are saved, click Run 3D Optimization on the bottom right to calibrate the UAV's 3D coordinates.
🎨 STEP 4: Drawing Keypoints onto Images
Once your work in the editor is done, double-click the 2-Gorselleri_Ciz.bat file.
The annotated images will be saved inside the dataset_annotated folder.
📦 STEP 5: Sending Back the Data
Once finished, zip only the updated dataset folder (e.g. dataset_updated.zip) and upload it to Drive.
