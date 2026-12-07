tooltip document:

# مستندات DAX – تحلیل روند فروش (Sales Trend)

## 1. Monthly Sales MoM Change % Tooltip

### هدف
محاسبه درصد تغییر فروش ماه جاری نسبت به ماه قبل، با استفاده از تقویم شمسی.

### کد DAX

```dax
Monthly Sales MoM Change % Tooltip =
VAR CurrentMonth =
    SELECTEDVALUE(DimDate[PersianMonthNo])
VAR CurrentYear =
    SELECTEDVALUE(DimDate[PersianYearInt])
VAR CurrentSales =
    [Total Sales]
VAR PreviousMonthSales =
    CALCULATE(
        [Total Sales],
        REMOVEFILTERS(
            DimDate[PersianMonthName],
            DimDate[PersianMonthNo],
            DimDate[PersianYearMonthStr]
        ),
        DimDate[PersianYearInt] = CurrentYear,
        DimDate[PersianMonthNo] = CurrentMonth - 1
    )
RETURN
    IF(
        CurrentMonth > 1
            && NOT ISBLANK(CurrentSales)
            && PreviousMonthSales > 0,
        DIVIDE(
            CurrentSales - PreviousMonthSales,
            PreviousMonthSales
        )
    )
```

### منطق محاسبه
- `CurrentMonth`: دریافت شماره ماه شمسی انتخاب‌شده.
- `CurrentYear`: دریافت سال شمسی انتخاب‌شده.
- `CurrentSales`: دریافت فروش ماه جاری.
- `PreviousMonthSales`: محاسبه فروش ماه قبل با حذف فیلترهای ماه و سال‌ماه و حفظ فیلتر سال.
- `DIVIDE`: محاسبه درصد تغییر فروش نسبت به ماه قبل.

### فرمول محاسباتی

\[
MoM\ Change = \frac{Current\ Sales-Previous\ Sales}{Previous\ Sales}
\]

### محدودیت
این نسخه برای ماه‌های ۲ تا ۱۲ طراحی شده است. مقایسه ماه اول سال با اسفند سال قبل هنوز پیاده‌سازی نشده است.

---

## 2. Monthly Sales Management Insight V2

### هدف
تبدیل نتیجه محاسبه تغییر فروش ماهانه به یک پیام مدیریتی پویا شامل وضعیت فروش، تفسیر عملکرد و اقدام پیشنهادی.

### کد DAX

```dax
Monthly Sales Management Insight V2 =
VAR Growth =
    [Monthly Sales MoM Change % Tooltip]

RETURN
SWITCH(
    TRUE(),

    ISBLANK(Growth),
        "اطلاعات کافی برای مقایسه فروش وجود ندارد.",

    Growth > 0,
        "وضعیت: رشد فروش"
            & UNICHAR(10)
            & "فروش نسبت به ماه قبل "
            & FORMAT(Growth, "0.0%")
            & " افزایش داشته است."
            & UNICHAR(10)
            & "اقدام پیشنهادی: محصولات و مشتریان مؤثر در رشد را شناسایی و پایداری آن را بررسی کنید.",

    Growth < 0,
        "وضعیت: کاهش فروش"
            & UNICHAR(10)
            & "فروش نسبت به ماه قبل "
            & FORMAT(ABS(Growth), "0.0%")
            & " کاهش داشته است."
            & UNICHAR(10)
            & "اقدام پیشنهادی: محصولات و مشتریان دارای بیشترین افت فروش را شناسایی و علت کاهش را بررسی کنید.",

    "وضعیت: فروش بدون تغییر"
        & UNICHAR(10)
        & "فروش نسبت به ماه قبل تغییری نداشته است."
        & UNICHAR(10)
        & "اقدام پیشنهادی: فرصت‌های افزایش فروش را بررسی کنید."
)
```

### منطق محاسبه و توابع

- `VAR`: ذخیره نتیجه نرخ تغییر فروش در متغیر Growth.
- `SWITCH(TRUE())`: بررسی وضعیت‌های مختلف فروش و انتخاب پیام متناسب با اولین شرط برقرار.
- `ISBLANK`: بررسی نبود مقدار قابل محاسبه.
- `FORMAT`: نمایش نرخ تغییر به شکل درصد با یک رقم اعشار.
- `ABS`: حذف علامت منفی از مقدار کاهش فروش برای نمایش خواناتر.
- `UNICHAR(10)`: ایجاد خط جدید در متن خروجی.

### وابستگی
این Measure از Measure زیر استفاده می‌کند:

`Monthly Sales MoM Change % Tooltip`

### کاربرد مدیریتی
نمایش خودکار وضعیت فروش و پیشنهاد بررسی عوامل مؤثر بر رشد یا افت فروش، هنگام مشاهده هر ماه در نمودار روند فروش.
-----------------------------------------------------------------------------------------
###رفع مشکل تفاوت رتبه بندی در نمودار وtooltip
1- عنوان: رفع اختلاف رتبه‌بندی ناشی از Floating Point Precision در RANKX
2-ROUND([Total Sales], 2)


### نکته تحلیلی
پیشنهادهای این Measure جهت بررسی مدیریتی هستند و به‌تنهایی علت رشد یا کاهش فروش را اثبات نمی‌کنند.

@@@ پیدا کردن اختلاف اعشار بین دو نوع نحوه ی محاسبه 
Debug Sales Difference = 
VAR CurrentMonth =
    SELECTEDVALUE(DimDate[PersianMonthNo])
VAR CurrentYear =
    SELECTEDVALUE(DimDate[PersianYearInt])
VAR CurrentSales =
    [Total Sales]
VAR MonthlySalesTable =
    CALCULATETABLE(
        ADDCOLUMNS(
            ALL(
                DimDate[PersianMonthNo],
                DimDate[PersianMonthName]
            ),
            "@MonthlySales", [Total Sales]
        ),
        REMOVEFILTERS(DimDate),
        DimDate[PersianYearInt] = CurrentYear
    )
VAR SalesFromTable =
    MAXX(
        FILTER(
            MonthlySalesTable,
            DimDate[PersianMonthNo] = CurrentMonth
        ),
        [@MonthlySales]
    )
RETURN
    FORMAT(CurrentSales, "0.0000000000")
        & " | "
        & FORMAT(SalesFromTable, "0.0000000000")
        & " | اختلاف: "
        & FORMAT(CurrentSales - SalesFromTable, "0.0000000000")
---------------------------------
### محاسبه رتبه بندی ماه ها در tooltip ---دلایلی که از کد داخل sales trend استفاده نکردیم اینه که کد IsInScope کنترل میکرد که نام/کد ماه حتما جزو فیلترهای ویژوال باشد درنتیجه وقتی در  too;tip  از آن استفاده کردیم چون نام/کد ماه را از کاربر میگیرد نتیجه را خالی بر می گرداند.حالا میتوانیم با حذف  ISINScope , round(total price) رتبه بندی را انجام دهیم. یه نمونه دیگر همراه با جدول مجازی نوشته شده است که کد آن در زیر قرار میگیرد
Monthly Sales Rank Tooltip = 
VAR CurrentYear =
    SELECTEDVALUE(DimDate[PersianYearInt])
VAR CurrentSales =
    ROUND([Total Sales],2)
VAR MonthlySalesTable =
    CALCULATETABLE(
        ADDCOLUMNS(
            FILTER(
                ALL(
                    DimDate[PersianMonthNo],
                    DimDate[PersianMonthName]
                ),
                NOT ISBLANK(DimDate[PersianMonthNo])
            ),
            "@MonthlySales", ROUND([Total Sales],2)
        ),
        REMOVEFILTERS(DimDate),
        DimDate[PersianYearInt] = CurrentYear
    )
RETURN
IF(
    NOT ISBLANK(CurrentYear)
        && NOT ISBLANK(CurrentSales),
    RANKX(
        MonthlySalesTable,
        [@MonthlySales],
        CurrentSales,
        DESC,
        DENSE
    )
)

------------------------------------------------------------------------------------------------
صفحه چهارم : تحلیل مشتریان  Customer Analytics
هدف : 1- شناخت مشتریان و بخش بندی مشتریان : چه تعداد مشتری فعال داریم ؟ چه سهمی از فروش شرکت دارند؟؟
2-وابستگی به مشتریان بزرگ : چه میزان از فروش وابسته به 10 مشتری اول است؟ آیا ریسک تمرکز مشتری داریم؟
3-حفظ و ریزش مشتریان : کدام مشتریان خریدشان را متوقف کرده اند؟ کدام مشتریان در معرض از دست رفتن هستند؟
4- سود آوری مشتریا : کدام مشتریان فروش بالا ولی سودآوری پایین دارند ؟ کدام مشتریان ارزشمندند؟
