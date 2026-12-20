# Distribution-Intelligence-BI
Enterprise Business Intelligence and Decision Support Platform using SQL Server, SSIS, Data Warehouse, Power BI and DAX.
# هوشمندی توزیع (Distribution Intelligence)
## سامانه هوش تجاری و پشتیبانی تصمیم‌گیری مدیریتی

**وضعیت پروژه: در حال توسعه (In Progress)**

---

## معرفی پروژه

پروژه «هوشمندی توزیع» با هدف طراحی و پیاده‌سازی یک بستر یکپارچه هوش تجاری (Business Intelligence) و پشتیبانی تصمیم‌گیری مدیریتی توسعه داده می‌شود.

هدف اصلی این پروژه، تبدیل داده‌های عملیاتی به اطلاعات تحلیلی و شاخص‌های مدیریتی است تا مدیران بتوانند عملکرد کسب‌وکار را ارزیابی کرده و تصمیمات آگاهانه‌تری اتخاذ کنند.

تمرکز اولیه پروژه بر تحلیل فروش، عملکرد محصولات و برندها و بررسی شاخص‌های سودآوری است.

## فناوری‌ها و ابزارهای مورد استفاده

- Microsoft SQL Server
- T-SQL
- SQL Server Integration Services (SSIS)
- Data Warehouse
- Star Schema
- Microsoft Power BI
- DAX
- Python (در مراحل توسعه تحلیل‌های پیشرفته)

## معماری راهکار

معماری پروژه بر اساس لایه‌های اصلی یک راهکار هوش تجاری طراحی شده است:

۱. **لایه منابع داده:** دریافت اطلاعات از سیستم‌های عملیاتی و پایگاه‌های داده

۲. **لایه یکپارچه‌سازی داده:** انتقال، پاک‌سازی و آماده‌سازی داده‌ها با استفاده از SSIS

۳. **لایه انبار داده:** سازمان‌دهی داده‌ها در ساختارهای تحلیلی و انبار داده

۴. **لایه مدل‌سازی و معنایی:** طراحی مدل داده و تعریف شاخص‌های محاسباتی با DAX

۵. **لایه تحلیل کسب‌وکار:** بررسی عملکرد و شناسایی روندها و الگوهای تجاری

۶. **لایه گزارش‌گیری:** ارائه داشبوردها و گزارش‌های مدیریتی در Power BI

## بخش‌های پیاده‌سازی‌شده

- آماده‌سازی داده‌ها در SQL Server
- طراحی و اجرای فرایند انتقال داده با SSIS
- ایجاد و بارگذاری جداول مرحله‌ای (Staging)
- مدل‌سازی داده در Power BI
- تعریف شاخص‌های فروش و سودآوری با DAX
- تحلیل روند فروش
- تحلیل سهم برندها و محصولات از فروش کل
- شناسایی ۱۰ محصول برتر بر اساس مبلغ فروش، تعداد فروش و سود
- محاسبه میانگین سود به‌ازای هر واحد محصول

## برنامه توسعه پروژه

در مراحل بعدی، بخش‌های زیر به راهکار اضافه خواهند شد:

- تحلیل خرید و تأمین‌کنندگان
- مدیریت و تحلیل موجودی کالا
- تحلیل مطالبات و بدهی‌ها
- تحلیل جریان نقدینگی و شاخص‌های مالی
- تحلیل عملکرد و بودجه
- طراحی داشبورد جامع مدیریت ارشد
- توسعه تحلیل‌های پیشرفته با Python

## منبع داده

در نسخه فعلی، از پایگاه داده نمونه Microsoft WideWorldImportersDW به‌عنوان منبع اصلی داده استفاده شده است.

این داده‌ها با هدف توسعه، آزمایش و نمایش قابلیت‌های تحلیلی پروژه مورد استفاده قرار گرفته‌اند و نماینده اطلاعات واقعی یک شرکت تجاری نیستند.

## اهداف پروژه

- پیاده‌سازی یک فرایند یکپارچه هوش تجاری از دریافت داده تا گزارش‌گیری
- تبدیل داده‌های عملیاتی به شاخص‌های قابل استفاده برای مدیریت
- ایجاد زیرساخت تحلیلی برای ارزیابی عملکرد کسب‌وکار
- شناسایی فرصت‌های بهبود عملکرد و افزایش سودآوری
- نمایش توانمندی‌های فنی و تحلیلی در طراحی و پیاده‌سازی راهکارهای BI

---
---

## پیش‌نمایش داشبورد Power BI

### تحلیل فروش و برند محصولات، مشتریان
01-Architecture/02-SQL/03-SSIS/04-PowerBI/Screenshots/RFM_Customer Segmentation.PNG

01-Architecture/02-SQL/03-SSIS/04-PowerBI/Screenshots/Customer Performance Analysis_Complete.PNG

https://github.com/msoleimani5-design/Distribution-Intelligence-BI/blob/main/01-Architecture/02-SQL/03-SSIS/04-PowerBI/Screenshots/Customer%20Performance%20Analysis.PNG

![Product & Brand Analysis](04-PowerBI/Screenshots/Product-Brand-Analysis.png)
https://github.com/msoleimani5-design/Distribution-Intelligence-BI/blob/main/01-Architecture/02-SQL/03-SSIS/04-PowerBI/Screenshots/Product-Brand-Analysis.png

https://github.com/msoleimani5-design/Distribution-Intelligence-BI/blob/main/01-Architecture/02-SQL/03-SSIS/04-PowerBI/Screenshots/Sales-Trend-Analysis.png

https://github.com/msoleimani5-design/Distribution-Intelligence-BI/blob/main/01-Architecture/02-SQL/03-SSIS/04-PowerBI/Screenshots/Product%20Profitability%20Analysis.PNG

**توسعه و پیاده‌سازی:** پروژه نمونه‌کار تخصصی هوش تجاری
