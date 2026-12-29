# Contributing to SUBU ASIC

[English](#english) · [Türkçe](#türkçe)

---

## English

This guide defines the basic Git and documentation workflow for `subu-asic-community` repositories.

### 1. Branching & Pull Requests

- Do not push directly to `main`. Create a short, descriptive branch for each change:
  - `docs/<topic>` — documentation updates, guides, README changes
  - `feat/<module>` — new RTL modules, scripts, or examples
  - `fix/<issue>` — bug fixes or timing/simulation corrections
- Open a Pull Request targeting `main`, explain what changed and why, and request a review from at least one team member.
- Keep each PR focused on a single topic so reviews stay fast and readable.

### 2. Commit Messages

Use clear, concise commit subjects following Conventional Commits:

```text
docs(readme): add lab structure and handbook links
feat(uart): add baud rate generator and testbench
fix(spi): resolve clock polarity edge case in mode 3
```

### 3. Pair Work & Co-Authoring

When two or more members work on a change together, credit every contributor with a `Co-authored-by:` trailer at the bottom of the commit message (leave two blank lines before the trailer):

```text
docs(repo): update onboarding guide


Co-authored-by: Name <id+username@users.noreply.github.com>
```

When merging a co-authored PR, prefer a regular merge commit (or keep all `Co-authored-by:` trailers intact if squashing) so GitHub attributes every contributor accurately.

### 4. Documentation & Privacy

- Public repositories provide bilingual English and Turkish documentation — either as paired `README.md` (English) + `README.tr.md` (Turkish) pages with top language-switch links, or a single bilingual README with jump links.
- Never commit API keys, credentials, private student data, or internal/unpublished competition designs to public repositories.
- When adding RTL or hardware designs, include simulation steps or testbench results so other members can reproduce your work.

---

## Türkçe

Bu rehber, `subu-asic-community` depolarındaki temel Git ve dokümantasyon akışını tanımlar.

### 1. Dal (Branch) ve Pull Request Akışı

- `main` dalına doğrudan push yapmayın. Her değişiklik için açıklayıcı bir dal açın:
  - `docs/<konu>` — dokümantasyon, kılavuz ve README güncellemeleri
  - `feat/<modül>` — yeni RTL modülleri, scriptler veya örnek tasarımlar
  - `fix/<sorun>` — hata, simülasyon veya zamanlama düzeltmeleri
- `main` dalına yönelik bir Pull Request açın, neyin neden değiştiğini kısaca yazın ve en az bir ekip arkadaşınızdan inceleme (review) isteyin.
- İncelemenin temiz ve hızlı olması için her PR'ı tek bir konuya odaklı tutun.

### 2. Commit Mesajları

Conventional Commits düzeninde kısa ve net başlıklar kullanın:

```text
docs(readme): birim yapisi ve kilavuz baglantilari eklendi
feat(uart): baud hizi uretici ve testbench eklendi
fix(spi): mode 3 saat polarite kosul hatasi duzeltildi
```

### 3. Ortak Çalışma (`Co-authored-by`)

Bir değişiklik üzerinde birden fazla üye birlikte çalıştıysa, commit mesajının sonuna (iki boş satır bırakarak) `Co-authored-by:` satırı ekleyin:

```text
docs(repo): baslangic rehberi guncellendi


Co-authored-by: Ad <id+kullaniciadi@users.noreply.github.com>
```

Ortak yazarlı bir PR'ı birleştirirken GitHub'ın tüm katkıcıları doğru eşleştirmesi için standart merge commit tercih edin (veya squash yapıyorsanız tüm `Co-authored-by:` satırlarını koruyun).

### 4. Dokümantasyon ve Gizlilik

- Açık (public) depolarda dokümantasyon İngilizce ve Türkçe olarak sunulur — üstte dil geçiş bağlantılı ayrı `README.md` (İngilizce) + `README.tr.md` (Türkçe) sayfaları veya geçiş bağlantılı tek dosya düzeni kullanılabilir.
- Açık depolara şifre, API anahtarı, kişisel öğrenci verisi veya gizli/yayınlanmamış yarışma tasarımları eklemeyin.
- RTL veya donanım tasarımı eklerken diğer üyelerin tekrar çalıştırabilmesi için simülasyon adımlarını veya testbench sonuçlarını ekleyin.
