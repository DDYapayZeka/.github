# Katkıda Bulunma Rehberi / Contributing Guide

> 🇹🇷 [Türkçe](#türkçe) | 🇬🇧 [English](#english)

---

## Türkçe

**DDYapayZeka** açık kaynak projelerine katkıda bulunmak istediğiniz için teşekkürler! Hata bildirimleri, dokümantasyon/çeviri iyileştirmeleri, iş akışı (workflow) güncellemeleri ve kod katkılarının tamamı memnuniyetle karşılanır.

Başlamadan önce lütfen [Davranış Kurallarımızı (CODE_OF_CONDUCT.md)](CODE_OF_CONDUCT.md) inceleyin.

### 1. Hata Bildirme ve Özellik İsteme

* Yeni bir Issue açmadan önce mevcut Issue'ları arayın.
* Hata bildirirken işletim sisteminizi, donanım/ortam bilgilerinizi, yeniden oluşturma adımlarını ve hata çıktısını paylaşın.
* Güvenlik açıklarını **herkese açık Issue olarak bildirmeyin**; [SECURITY.md](SECURITY.md) içindeki özel bildirim sürecini izleyin.

### 2. Pull Request (PR) Akışı

1. İlgili depoyu kendi hesabınıza **fork** edin ve klonlayın.
2. Anlamlı bir dal (*branch*) oluşturun (`fix/...`, `feat/...`, `docs/...`).
3. Değişikliklerinizi yerel ortamda test edin. Büyük ikili dosyaları, API anahtarlarını veya indirilmiş model ağırlıklarını commit etmeyin.
4. Değişikliklerinizi anlaşılır commit mesajlarıyla kaydedin ve `main` dalına Pull Request açın.
5. PR şablonunu doldurun; ilgili bir Issue varsa `Closes #<issue-no>` şeklinde bağlayın.

---

## English

Thank you for contributing to **DDYapayZeka** open-source projects! Bug reports, documentation and localization improvements, workflow updates, and code contributions are all welcome.

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before participating.

### 1. Reporting Bugs & Requesting Features

* Search existing issues before opening a new one.
* When reporting bugs, include your OS/environment details, reproduction steps, and error logs.
* **Do not report security vulnerabilities in public issues**; follow [SECURITY.md](SECURITY.md) instead.

### 2. Pull Request Workflow

1. **Fork** the repository and clone it locally.
2. Create a descriptive branch (`fix/...`, `feat/...`, `docs/...`).
3. Test your changes locally. Do not commit large binaries, model weights, API keys, or secrets.
4. Keep commits clean and open a Pull Request targeting `main`.
5. Fill out the PR template and link related issues with `Closes #<issue-number>`.
