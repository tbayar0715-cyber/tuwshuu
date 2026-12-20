# tuwshuu
<!DOCTYPE html>
<html>
<head>
     <title>tuvshinbayar</title>
</head>
<body>
     <h1>Welcome to website</h1>
     <h2>buyan daaj yavaarai</h2>
     <p>:Лаб 1. Класс ба объект


Oyutan хоосон класс зохиож 2 объект үүсгэ, тус бүрд ner, nas шинж оноо (Бат 18, Сараа 17). Мэдээллийг хэвлэ.

Nohoi класс: medeelel() нэр, насыг хэвлэнэ. hutsah() нэрийг хэлээд "Ваф ваф!" гэж хэвлэнэ. "Хэсэг", 3 настай нохой үүсгэж хоёр методыг дууд.

Utas класс: tsenegleh(self, huvi) нь self.tseneg дээр huvi нэмээд цэнэглэсэн хувь болон одоогийн цэнэгийг хэвлэнэ. Батын утас (20%, +30%), Сараагийн утас (50%, +10%). Эцэст нь хоёр утасны цэнэгийг хэвлэж, нэг нь нөгөөдөө нөлөөлөхгүйг харуул.

Лаб 2. __init__ ба метод

1.Nom класс: __init__(ner, zohiogch, huudas), medeelel() хэвлэнэ. 2 ном: "Говийн үлгэр" (С.Сараа, 120), "Python эхлэл" (Б.Бат, 250).

2.Tasalbar класс: __init__(kino, une=8000, too=1). niit() нийт үнийг буцаана, hevleh() нь niit()-ийг дуудаж хэвлэнэ. 3 тасалбар: "Чингис хаан" (зөвхөн нэр), "Тэмүүжин" (too=3), "Хүүхэлдэйн кино" (5000, 2).

3.Hadgalamj класс: __init__(ezen, uldegdel=0). medeelel(), hiih(dun) (нэмээд medeelel() дууд), avah(dun) (их бол "Үлдэгдэл хүрэлцэхгүй байна!", үгүй бол хасна, эцэст нь medeelel()). Батын хадгаламжаар: мэдээлэл хэвлэ, 10000 хий, 3000 ав, 20000 авахыг оролд.

Лаб 3. Encapsulation ба Property

1.Hereglegch(ner, nuuts_ug): нууц үг нь __nuuts_ug. nevtreh(ug) зөв бол "Амжилттай нэвтэрлээ", буруу бол "Нууц үг буруу байна" (нэртэй). nuuts_ug_solih(huuchin, shine) зөв бол "Нууц үг солигдлоо", буруу бол "Хуучин нууц үг буруу тул солих боломжгүй". "Бат", "1234"-өөр: "1111"-ээр нэвтэр, "1234"-өөр нэвтэр, "0000"→"abcd" оролд, "1234"→"abcd" соль, "abcd"-ээр нэвтэр.

2.Baraa(ner, une, too): үнэ, тоо нуугдсан. une setter зөвхөн 0-ээс их утга авна, үгүй бол "Үнэ 0-ээс их байх ёстой!". too setter 0 ба түүнээс их утга авна, үгүй бол "Тоо сөрөг байж болохгүй!". "Талх" 2500₮, 10 ширхэг. Хэвлэ, үнэ 0 ба тоо -3 болгох гэж оролд, дахин хэвлэ, дараа нь 2800 ба 7 болгоод хэвлэ.

3.Oyutan(ner, onoo): ner зөвхөн уншдаг property. onoo setter 0-100 хооронд л авна, үгүй бол "<оноо> буруу оноо. 0-100 хооронд байх ёстой!". unelgee тооцоолдог property (90+ A, 80-89 B, 70-79 C, 60-69 D, бусад F). Сараа 85 → хэвлэ, 120 болгох гэж оролд, 95 болгоод хэвлэ.

Лаб 4. Abstract, static/class method, Enum

1.Durs abstract класс: abstract talbai(), perimetr(), энгийн medeelel() (нэр, талбай, периметр). TegshUntsugt(urt, urgun) ("Тэгш өнцөгт") ба Kvadrat(tal) ("Квадрат"). 5x3 тэгш өнцөгт, 4 талтай квадрат хэвлэ.

2.Oyutan(ner, nas): классын хувьсагч too, @staticmethod nasand_hursen(nas) (18+ бол True), @classmethod text_ees(text) ("Сараа,17"), @classmethod niit(). Бат (18) энгийнээр, Сараа (17), Тэмүүлэн (19) текстээс. Нэр, нас, насанд хүрсэн эсэх, нийт тоог хэвлэ.

3.Tolov Enum (HULEEGDEJ_BUI=1, BELTGEJ_BUI=2, BELEN=3). Zahialga: dugaar_tooluur=100, захиалга бүр 101, 102… дугаар авна. Төлөв нуугдмал __tolov, tolov зөвхөн уншдаг property. daraagiin_shat() дараагийн төлөвт шилжиж "#<дугаар> <хоол>: <төлөв>" хэвлэнэ. Аль хэдийн BELEN бол "#<дугаар> аль хэдийн бэлэн болсон". "Бууз", "Хуушуур" захиалга: дугаар, төлөв хэвлэ, буузыг 3 удаа, хуушуурыг 1 удаа шилжүүл.

Лаб 5. Удамшил ба super()

Amitan(ner, nas) эцэг: medeelel(), idah(). Nohoi.hutsah(), Muur.miyaaglah() (хүү классуудад __init__ бичихгүй). "Хэсэг" (3 настай) нохой, "Цагаахан" (2 настай) муур үүсгэж 3 методыг дууд.

Ajiltan(ner, tsalin): orlogo(), medeelel(). Menejer нэмж bagiin_too авна, orlogo()-д гишүүн бүрд 50000₮ нэмнэ (override), medeelel() нэмж " Багийн гишүүд: <тоо>" хэвлэнэ (өргөтгөнө). Бат (1500000₮) ажилтан, Сараа (2000000₮, 4 гишүүн) менежер.

Teever(ner, hurd) → Mashin(ner, hurd, suudal) → Avtobus(ner, hurd, suudal, chiglel). hurd property setter 0-200 хүлээж авна, үгүй бол "<нэр>: <хурд> км/ц хурд боломжгүй!". medeelel() бүр өргөтгөгдөнө. Дугуй (25), Приус (90, 5 суудал), Автобус (60, 40 суудал, "Сансар - Зайсан"). Автобусны хурдыг 300 болгох гэж оролд, 3-ыг жагсаалтаар хэвлэ. isinstance(avtobus, Mashin) ба isinstance(mashin, Avtobus) хэвлэ.

Лаб 6. Composition ба object

Hodolguur(huch) asaah()-тай. Mashin(ner, hodolguur) yavah()-тай: "бэлэн боллоо", хөдөлгүүр асаах, "явлаа!". 150 морины хүчтэй хөдөлгүүртэй "Приус", эцэст нь машинаар дамжуулж хүчийг хэвлэ.

Oyutan(ner, onoo), Angi(ner): nemeh, dundaj, shildeg (хамгийн өндөр оноотой оюутны объект), hevleh. "IT 1-4": Бат 78, Сараа 92, Тэмүүлэн 85, Номин 65.

Nom(ner, zohiogch), ElektronNom(Nom) (+hemjee MB), NomiinSan(ner): nemeh, hevleh (дугаарласан), haih(ner) (олдвол хэвлээд буцаана, үгүй бол "'<нэр>' ном олдсонгүй", None). Номууд: "Говийн үлгэр", "Python эхлэл" (12 MB, цахим), "Математик". "Python эхлэл", "Физик"-ийг хай, ElektronNom.__mro__ хэвлэ.

Лаб 7. Polymorphism

Amitan(ner): duu_garah() "..." буцаана, medeelel() нэг удаа л бичигдэнэ. Nohoi, Muur, Uher, Honi зөвхөн duu_garah()-г override (Ваф ваф!, Мяу!, Мөөө!, Мээ!). Хэсэг, Цагаахан, Бор, Хурга, Загас (энгийн Amitan)-г нэг жагсаалтад хийж давт.

Durs abstract (talbai()), TegshUntsugt, Kvadrat, Gurvaljin(suuri, undur). Функцүүд: niit_talbai(dursuud), hamgiin_tom(dursuud). 5x3, 4, 6x7 гурвалжин.

Duck typing: Yavgan, Mashin, Drone (классын хувьсагч ner, une(km), hugatsaa(km)). Явган: 1000+км×500, км×15. Машин: 3000+км×300, 10+км×3. Дрон: 5000, км×2. haritsuulah(hurgeltuud, km) үнэ, хугацааг хэвлээд хамгийн хямдыг олно. 2 км, 10 км-ээр харьцуул.

Лаб 8. Interface

Tsenegledeg interface (tsenegleh(minut), tseneg()). Utas (минутад 2%), Zuuvan (минутад 1%), 100%-иас хэтрэхгүй (min). bugdiig_tsenegleh(tonoglol, minut). Утас 20%, Зөөврийн компьютер 40%; 30 минут, дахин 30 минут.

Guidag, Usardag, Shiddeg interface. Sagsanbombogchin (гүйнэ, үсэрнэ, шиднэ), Guigch (гүйнэ), Tuulai (гүйнэ, үсэрнэ). guih_tsag, usrah_tsag, shideh_tsag функцүүд isinstance-ээр шүүнэ.

Hongololt interface (hongolokh(dun), tailbar()). HongololtGui, HuviinHongololt(huvi), TogtmolHongololt(hemjee) (max(0, ...)). Kassa хөнгөлөлтийн объект хадгална (composition), tootsoh(dun) хэвлэнэ. Kassa-д "хувь", "тогтмол" гэсэн үг орохгүй. 10000₮ хөнгөлөлтгүй, 20%, 3000₮, дараа нь 2000₮ 3000₮-ийн хөнгөлөлттэй.

Лаб 9. Magic methods I: __str__, __repr__, __eq__

Nom(ner, zohiogch, on) класс зохио. __str__ нь "Говийн үлгэр" - С.Сараа (2019) хэлбэрээр (нэрийг давхар хашилтад хийж) буцаана. __repr__ нь Nom('Говийн үлгэр', 'С.Сараа', 2019) хэлбэрээр буцаана. "Говийн үлгэр" (С.Сараа, 2019), "Python эхлэл" (Б.Бат, 2023) номыг үүсгэ. Хоёуланг нь тус тусад нь хэвлэ, жагсаалтаар нь хэвлэ, "Шинэ ном: " гэсэн текстэд 2 дахь номыг залгаж хэвлэ.

Tsag(tsag, minut) класс зохио. niit_minut() шөнө дундаас хойших минутыг буцаана. __str__ нь "09:05" хэлбэртэй. __eq__ нь нийт минут ижил бол тэнцүү. __lt__ нь нийт минут бага бол эрт. 09:05, 10:35, 09:05 цагуудыг хэвлэ. 1 ба 3-ыг ==-ээр, 1 ба 2-ыг == болон !=-ээр харьцуул. 1 дэх нь 2 дахиасаа эрт эсэхийг шалга. Эцэст нь 14:00, 08:30, 11:45-ыг эрэмбэлж хэвлэ.

Oyutan(kod, ner, onoo) класс зохио. onoo нь 0-100 хооронд шалгадаг property, буруу бол "<нэр>: <оноо> оноо буруу!" хэвлээд 0 хэвээр үлдэнэ. __str__ нь "B001 Бат: 78" хэлбэртэй. __eq__ нь оюутны код ижил бол нэг оюутан. __lt__ нь оноогоор харьцуулна. Angi(ner) класс: nemeh(oyutan) нь аль хэдийн байвал (in) "<код> кодтой оюутан аль хэдийн бүртгэлтэй!" хэвлээд нэмэхгүй. jagsaalt() нь өндөр оноотойгоос нь эхлэн дугаарлаж хэвлэнэ. "IT 1-4" ангид Бат (B001, 78), Сараа (B002, 92), Тэмүүлэн (B003, 85), Сараа (B002, 92)-г дахин, Номин (B004, 120)-г нэм, жагсаалтыг хэвлэ.

Лаб 10. Magic methods

Vektor(x, y): __str__, __add__, __sub__, __mul__, __eq__. a=(2,3), b=(5,1): a+b, b-a, a*3, a+b == (7,4), a == b.

Sags(ezen): бараа (ner, une) tuple-ээр. nemeh, niit, __len__, __getitem__, __contains__(ner), __add__ (эзэн "<эзэн1> ба <эзэн2>"), __str__ (len(self) ашигла). Батын сагс: Талх 2500, Сүү 3000. Сараагийн: Алим 4000. Хоёрыг хэвлэ, Батын эхний бараа, "Сүү", "Алим" байгаа эсэх, нэмсэн сагс, барааг давтан хэвлэ.

MyString: __str__, __len__, __add__ (дундаа зайтай), __mul__, __getitem__, __contains__, __eq__ (том жижиг ялгахгүй), ugiin_too(), urvuu(). "Python бол гоё" текстээр бүх үйлдлийг хэвлэ.

Лаб 11. Exception

tootsoh(a_text, b_text): ValueError, ZeroDivisionError, else (хариу), finally ("Тооцоо дууслаа"). ("10","4"), ("10","0"), ("abc","2").

Oyutan(ner, onoo): setter нь бүхэл тоо биш бол TypeError, 0-100-аас гадуур бол ValueError шиднэ. Өгөгдөл: Бат 78, Сараа 120, Тэмүүлэн "наян", Номин 95. Алдааг "<нэр>: <төрөл> - <тайлбар>" хэвлэ, бүртгэгдсэнийг хэвлэ.

ZahialgaAldaa(Exception), HoolDuussan, BuruuToo. GalTogoo.zahialah(hool, too): тоо ≤ 0 → BuruuToo, цэсэнд байхгүй → ZahialgaAldaa, хүрэлцэхгүй → HoolDuussan. Алдаа бүрийг тусад нь барь (эцэг класс сүүлд), амжилттайг else-ээр тоол, эцэст нь тоо ба үлдэгдлийг хэвлэ.

Лаб 12. Файл, CSV, JSON

Temdeglel(file): tseverleh() ("w"), nemeh(text) (ард нэмнэ), unshih() (readlines(), дугаарласан, файл байхгүй бол "<файл>: файл олдсонгүй"). temdeglel.txt-д 3 тэмдэглэл, дараа нь baihgui.txt-г унш.

Oyutan(ner, onoo): Бат 78, Сараа 92, Тэмүүлэн 85, Номин 65-г dun.csv-д хадгал, DictReader-ээр буцааж уншиж объект үүсгэ. Тоо, дундаж, 80+ оноотойг хэвлэ.

Baraa(ner, une, too) (__str__, to_dict, from_dict), Aguulah (nemeh, hevleh, hadgalah(file), @classmethod achaalah(file): файл байхгүй/эвдэрсэн бол мэдээд хоосон агуулах буцаана). Гурил, Мах, Сонгино-г aguulah.json-д хадгалж ачаал. baihgui.json, мөн эвдэрхий evderhii.json-г ачаал.

Лаб 13. Module ба package

q1/durs.py: toirgiin_talbai(r) (round 2), kvadratyn_talbai(tal), gipotenuz(a, b). main.py import-ийн 3 хэлбэрээр (import durs, from durs import ..., import durs as d) ашиглана.

q2/oyutan.py: Oyutan (unelgee(), __str__ "Бат: 78 (C)"), төгсгөлд if __name__ == "__main__": дотор "Туршилт" 95, 50. main.py Бат 78, Сараа 92, Номин 65-г хэвлэнэ.

q3/delguur package: baraa.py, sags.py (relative import, nemeh Baraa биш бол TypeError("Зөвхөн Baraa нэмнэ"), __len__, niit()), __init__.py. main.py: Талх 2500, Сүү 3000, Алим 4000, "Чихэр" оролдож алдааг барь. Бараа, тоо, нийт дүнг хэвлэ. random.seed(3) + random.choice([5,10,15,20]) хөнгөлөлт, төлөх дүн.

Лаб 14. pytest

tootsoolol.py өгөгдсөн. test_tootsoolol.py: test_nemeh (2+3=5), test_nemeh_sorog (-4+1=-3), test_huvaah (10/4=2.5), test_dundaj (approx, [0.1,0.2,0.3] → 0.2), test_tegt_huvaah (ZeroDivisionError).

hadgalamj.py өгөгдсөн. test_hadgalamj.py: dans fixture (Бат, 10000). test_ehnii_uldegdel, test_hiih (5000 → 15000), test_avah (3000 → 7000), test_ih_avah (20000 → "хүрэлцэхгүй" ValueError, үлдэгдэл 10000), test_sorog_hiih (-100 → "эерэг" ValueError).

sags.py-д hongololt_huvi(dun) нэм (50000+ → 15, 10000+ → 5, бусад 0). tests/test_sags.py: sags fixture (Талх 2500, Сүү 3000). test_too (2), test_niit (5500), test_nemeh (Алим нэмээд 3, 9500), test_buruu_zuil ("Чихэр" → TypeError "Baraa"), test_hongololt (parametrize: 9999→0, 10000→5, 49999→5, 50000→15). Тестийг төслийн үндсэн хавтаснаас ажиллуул.</p>
</body>
</html>
