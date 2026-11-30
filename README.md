# Otonom Keşif Robotu

ROS 2 Humble, Gazebo Classic, SLAM ve Nav2 ile mobil robot keşfi üzerine eğitim amaçlı simülasyon çalışması. Bu depo şu anda kaydedilmiş harita ve geliştirme notlarını içerir; çalıştırılabilir ROS paketi henüz depoda yoktur.

## Hedef

Simülasyondaki robot bilinmeyen bir ortamı otonom olarak keşfeder, haritayı çıkarır ve bu haritada verilen hedeflere engellerden kaçarak gider.

## Mimari

- **Simülasyon:** Gazebo Classic 11, TurtleBot3 (burger)
- **Algı ve konumlama:** LiDAR, odometri, IMU, slam_toolbox
- **Navigasyon:** Nav2 (global/local costmap, planner, controller)
- **Otonom keşif:** Frontier exploration
- **Görselleştirme:** RViz2

Veri akışı: sensörler -> SLAM -> harita + konum -> Nav2 -> `cmd_vel` -> Gazebo -> yeni sensör verisi

## Yol haritası

- [x] Ortam kurulumu ve duman testi (Gazebo, /scan, RViz2)
- [x] Manuel SLAM ile harita çıkarma (maps/ klasöründe)
- [ ] Kayıtlı haritada Nav2 ile otonom gezinme
- [ ] Frontier exploration ile otonom keşif
- [ ] Dinamik engeller ve parametre ayarı
- [ ] Ölçümler ve demo videosu

## Ortam

Ubuntu 22.04, ROS 2 Humble, Gazebo Classic 11.10.2, The Construct (bulut ortamı)

## Durum notu
Önceki çalışma notuna göre Nav2 ile kısa hedefler başarılı olmuştur. Bu sonuç yeni bir çalıştırmayla doğrulanmamıştır. Depoda [harita görüntüsü](maps/turtlebot3_world_map.pgm) ve [YAML tanımı](maps/turtlebot3_world_map.yaml) bulunur. Launch dosyaları, ROS paketleri, parametreler ve deney kayıtları olmadan yeniden üretilebilir otonom gezinme iddiasında bulunulamaz.

## Sonraki doğrulama adımı

Mevcut çalışma ortamından kaynak paketleri ve yapılandırmaları geri kazan, ayrı simülasyon ortamında derleme/başlatma kontrollerini kaydet, ardından demo ve sonuçları ekle. Fiziksel robot doğrulaması ayrı bir aşamadır.

