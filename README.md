# Noor Exchange — Product engineering showcase

[English](#product-context) · [فارسی](#معرفی-فارسی) · [Organization](https://github.com/Noor-Exchange)

**Stage:** Software development complete (owner-reported); commercial launch not asserted  
**Product engineering and technical direction:** [Mohsen Mousavi (Seyed Mohsen Mousavi Moghaddam)](https://github.com/SeyedMohsenMousaviMoghaddam)

## Product context

Noor Exchange is an online digital-asset and precious-metals exchange software project. Development is described as complete by the product owner; commercial launch and operations are separate from software delivery.

## Engineering challenge

Turning a complex transactional business into coherent user, operator and service experiences while keeping responsibilities and operational review distinct.

## My contribution

Mohsen Mousavi led product engineering and technical direction from requirements and scope through architecture and software delivery. This is a software-engineering case study, not a financial service offer.

## Engineering decisions and work

| Area | Product engineering perspective |
|---|---|
| **Product surfaces** | Separate the public experience, user-facing application and operational workflows. |
| **Domain responsibilities** | Distinguish transaction records, market information and business workflows at an architectural level. |
| **Runtime choices** | The project documentation describes TypeScript, Go and Python; use runtimes appropriate to different responsibilities. |
| **Delivery discipline** | Architectural decisions and documented phases make development reviewable; operational readiness requires separate verification. |

### Conceptual product map

The diagram is a public, simplified illustration of product responsibilities, not an internal deployment diagram or a claim that every part is released.

```mermaid
flowchart LR
  A[Public experience] --> C[Product workflows]
  B[User experience] --> C
  D[Operator experience] --> C
  C --> E[Transaction records]
  C --> F[Market information]
```

## Evidence and limits

The engineering documentation describes a multi-application product, architectural decisions, transaction and market-data components, and delivery phases. No deployment claim, security audit, custody configuration, customer information, trading performance, licensing or regulatory approval is asserted or exposed.

**Public scope:** This is a curated product-engineering case study, not an open-source release of the underlying product. Where a capability is still in design or development, it is described as such. Private source code, internal architecture details and confidential data remain private. Quantitative outcomes are not stated without a verified baseline and measurement.

## Related work

[Parto Arad company portfolio](https://github.com/PartoArad/arad-showcase) · [Personal engineering portfolio](https://github.com/SeyedMohsenMousaviMoghaddam) · [LinkedIn](https://www.linkedin.com/in/seyedmohsenmousavi/)

---

## معرفی فارسی

**صرافی نور** — نمونه‌کار مهندسی محصول

صرافی نور پروژه نرم‌افزاری مبادله آنلاین دارایی‌های دیجیتال و فلزات گران‌بهاست. بنا بر اعلام مالک محصول، توسعه نرم‌افزار کامل شده است؛ عرضه تجاری و بهره‌برداری موضوعی جداگانه است.

نقش محسن موسوی: هدایت مهندسی محصول از تحلیل نیازمندی و تعریف دامنه تا معماری و تحویل نرم‌افزار، شامل تجربه کاربر و فرایندهای عملیاتی.

تمرکز مهندسی: تفکیک تجربه عمومی، کاربر و اپراتور، مرزبندی مسئولیت‌های تراکنش و داده بازار، استفاده متناسب از فناوری و مستندسازی تصمیم‌ها. جزئیات امنیتی، اطلاعات مشتری و ادعاهای مالی یا نظارتی در این مخزن منتشر نمی‌شوند.

**وضعیت:** تکمیل توسعه به‌معنی آمادگی بهره‌برداری، مجوز، تأیید امنیتی، تضمین عملکرد یا عرضه خدمات مالی نیست. این صفحه صرفاً نمونه‌کار مهندسی محصول است.

این مخزن معرفی عمومی و خلاصه‌ای از مسیر مهندسی محصول است؛ کد محصول، داده محرمانه، جزئیات زیرساخت و نتایج تأییدنشده منتشر نشده‌اند.

[پروفایل محسن موسوی](https://github.com/SeyedMohsenMousaviMoghaddam) · [لینکدین](https://www.linkedin.com/in/seyedmohsenmousavi/) · [سازمان گیت‌هاب](https://github.com/Noor-Exchange)
