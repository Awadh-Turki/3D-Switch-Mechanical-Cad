# 3D Switch Enclosure — Mechanical CAD Design
# التصميم الميكانيكي ثلاثي الأبعاد لهيكل مفتاح كهربائي (Switch)

Mechanical design, 3D assembly, exploded presentation, and 2D engineering drawings for a custom switch enclosure developed in **Autodesk Inventor**.

تصميم ميكانيكي ثلاثي الأبعاد، تجميع هندسي، عرض تفكيكي، ومخططات تنفيذية ثنائية الأبعاد لهيكل مفتاح كهربائي (Switch) باستخدام برنامج **Autodesk Inventor**.

---

## Project Scope & Role | نطاق المشروع ودوري فيه

- **Role:** Mechanical Design & 3D CAD Modeling (Subsystem Lead in a collaborative engineering team alongside Electrical Design and Documentation members).
- **الدور:** التصميم الميكانيكي والنمذجة ثلاثية الأبعاد (مسؤول الجانب الميكانيكي ضمن فريق هندسي مشترك شمل التصميم الكهربائي والتوثيق).

---

## Mechanical Components | المكونات الميكانيكية

- **Main Switch Body / Housing (`Test OK.ipt`):** Core structural enclosure housing the internal switch mechanism.
  **الجسم الرئيسي للسويتش:** الهيكل الأساسي الذي يحتضن الأجزاء الداخلية للمفتاح.
- **Front Faceplate (`FACE.ipt`):** External user-facing cover interface aligned with the main housing.
  **الواجهة الأمامية:** الغطاء الخارجي الأمامي المتوافق مع أبعاد الهيكل الرئيسي.
- **Mounting Cage / Frame (`Cage.ipt`):** Structural support cage ensuring mechanical stability and proper alignment.
  **القفص / الإطار الداعم:** هيكل التثبيت لضمان ثبات القطع وتطابقها الميكانيكي.
- **Full Assembly & Exploded View (`Assembly1.iam`, `Assembly1.ipn`):** Complete constrained 3D assembly and animated disassembly sequence (`Storyboard1.wmv`).
  **التجميع الكامل والعرض التفكيكي:** ملف التجميع الكامل مع قيود الحركة وفيديو يوضح خطوات التركيب والتفكيك.

---

## Repository Structure | هيكل الملفات

```text
3d-switch-mechanical-cad/
├── cad/                          # Native Autodesk Inventor & AutoCAD files (.iam, .ipt, .ipn, .dwg, .ipj)
├── drawings/                     # 2D orthographic & assembly technical drawings (.pdf)
│   ├── Assembly.pdf              # Full assembly drawing | مخطط التجميع الكامل
│   ├── Cage design.pdf           # Cage component drawing | مخطط قطعة الإطار
│   ├── Face_Design.pdf           # Front faceplate drawing | مخطط الواجهة الأمامية
│   ├── TestOK.pdf                # Main switch housing drawing | مخطط الجسم الرئيسي
│   └── A.pdf                     # Supplemental technical sheet | لوحة هندسية إضافية
├── media/                        # Exploded assembly animation (Storyboard1.wmv) & renders
└── README.md                     # Bilingual project documentation | ملف التوثيق باللغتين
