
        // byte --> short --> int --> long

        // Double : 64 bit - 8 byte

        // Float : 32 bit - 4 byte
        
        // Otomatik Dönüştürme :  int --> float ---> double
        
        // Char Veri Tipi : Karakterleri göstermek için kullanılır. 2 byte yer kaplar. 2^16 tane karakter simgelenebilir.

        // Boolean Veri Tipi : Koşul Durumlarında kullanılır. true veya false değeri alır.

        /*
        + ---> Toplama Operatörü
        - ---> Çıkarma Operatörü
        / ---> Bölme Operatörü
        * ---> Çarpma Operatörü
        % ---> Kalan Operatörü

        */

        /*int yas = scanner.nextInt();
        scanner.nextLine(); // Dummy
        
        String isim = scanner.nextLine();
        
        System.out.println("Yaş: " + yas);
        System.out.println("İsim: " + isim);*/

        /*

        if (kosul) {
            Koşul sağlanınca(true) bu blok çalışır. 
        
        }
        
        else {
            Bu bloğun üstündeki herhangi bir koşul sağlanmadığında bu blok çalışır.
        
        }
        
        */

        /*

        if (kosul) {
        
        
        }
        else if (baska bir kosul) {
        
        }
        
        else if (baska bir kosul) {
        
        }
        
                //
                //
        else {
        
            
        }
        
        */

        /*

        Karşılaştırma Operatörleri
        
        == ---> Eşit mi ? 
        != ---> Eşit Değil mi ?
        > ----> Büyük mü ?
        >= ---> Büyük veya Eşit mi ?
        < ----> Küçük mü ? 
        <= ----> Küçük veya Eşit mi ? 
        
        */

         /*

          Mantıksal Operatörler
          && --> and Operatörü
          Bütün sonuçlar kendi içinde true ise genel sonuç true, en az birisi bile false ise genel sonuç false olur.
          
          || --> or Operatörü
          Sonuçlardan en az birisi bile true ise genel sonuç true,hepsi false ise genel sonuç false olur.
        
          ! ---> not Operatörü   
    
          */

        /*

        switch(op) {
            case durum1:
                islemler
                break
            case durum2:
                islemler
                
                break
                //
                //
            default:
                islemler
                break
        
        
        }
        
        */

       /*

        for (baslatma ; kosul ; artırma veya azaltma işlemleri) {
            Döngü koşulumuz doğru olduğu sürece burası çalışacak.
        
        }
        
        */
       
        /*

        while(döngü koşulu) {
            // Koşul doğru olduğu sürece çalışır.
        }
        
        */

        /*

        do {
            // Koşul doğru olduğu sürece
            // whiledan farkı en az bir kere çalışmasının garanti olması.
        
        }while(koşul);
        
        
        */

        /*

            break anahtar kelimesi
         
            Döngü herhangi bir yerde ve herhangi bir zamanda break ifadesiyle karşılaştığı zaman çalışmasını durdurur.
            Böylelikle döngü hiçbir koşula bağlı kalmadan sonlanmış olur.
            
            break ifadesi sadece ve sadece içinde bulunduğu döngüyü sonlandırır. Eğer iç içe döngüler varsa
            ve içteki döngüde break kullanılmışsa sadece içteki döngü sona erer.
         
            continue anahtar kelimesi 
            
            Döngü herhangi bir yerde ve herhangi bir zamanda continue ifadesiyle karşılaştığı zaman geri kalan 
            işlemlerini yapmadan direk döngü bloğunun başına döner.
        
        */

        /*

        Erişim_Belirleyici(Opsiyonel) Ekstra_Özellikler Dönüş_Tipi Fonksiyon_Adı(Parametreler){
            // Burası Fonksiyon Bloğu
        
            // Fonksiyonun yapacağı işlemler burada olacak.
        
        
        }

        */

        /*
        Wrapper Class 
        
        boolean ------> Boolean
        char ---------> Character
        byte ---------> Byte
        short --------> Short
        int ----------> Integer
        long ---------> Long
        float --------> Float
        double -------> Double
        
        
        */
        
        /* 

        for (int i = 0; i < 10;i++) {
            
            arraylist2.add(Integer.valueOf(i*4)); // Autoboxing
            
        }
        for (int i = 0; i< arraylist2.size() ; i++) {
            System.out.println(arraylist2.get(i).intValue()); // Unboxing
            
        }

        */
       
        
        /*

        1. Statik Olmayan Inner Classlar
        2. Statik Inner Classlar
        3. Lokal(Yerel) Inner Classlar
        4. Anonymous(Anonim) Inner Classlar
        
        */


        /*

        Access Modifiers- Erişim Belirleyiciler

        Erişim Belirleyiciler 2 düzeyde erişimi belirlerler.

        Sınıf Düzeyinde Erişim Belirleyiciler

        public : Bir class eğer public yazılmışsa bu classa paketin içindeki ve paketin dışındaki
        tüm classlar tarafından erişilir.

        default: default erişim belirleyici kullanmamak anlamına gelir. 
        Eğer bir class hiçbir erişim belirleyici kullanmadan yazılmışsa, bu class'a sadece aynı paketin içindeki 
        classlar erişebilir. Paketin dışındaki classlar bu class'a erişemez.

        *** protected, private erişim belirleyiciler classlar için kullanılamazlar.


        Metod ve Özellik Düzeyinde Erişim Belirleyiciler


        public: Eğer bir metod veya özellik(class member veya alan) public olarak tanımlanmışsa , 
        bu alana paketin içindeki ve dışındaki tüm classlar erişebilir. 
        Ancak tabii ki bu alanın içinde bulunduğu classın da erişilebilir olması gerekir.

        default: Eğer bir metod veya özellik tanımlanırken hiçbir erişim belirleyici kullanılmamışsa (default),
        bu alana sadece kendi paketindeki classlar erişebilir.

        protected : Eğer bir metod veya özellik(class member veya alan) protected olarak tanımlanmışsa, 
        bu alana aynı paketin içindeki diğer classlar tarafından erişilebilir. Paketin dışındaki classlar ise 
        sadece ve sadece bu alanın bulunduğu classın bir alt classıysa erişebilir.

        private: Eğer bir alan private olarak tanımlanmışsa bu alana sadece kendi classı erişebilir.


        Daha önceden öğrendiğimiz gibi bir metodun içinde tanımlanmış değişkenler lokal değişken olarak 
        tanımlanırlar.Yani,
        bu değişkenlere diğer metodlardan ve classlardan erişilemez. Bundan dolayı bu değişkenlere access modifier 
        eklenemez.

        */

        /*

        HashMap Sınıfı

        1. Değerleri Key(Anahtar) ve Value(Değer) olarak depolar. Her key'e karşılık
        gelen bir tane değer bulunur.
        2. Bir anahtar sadece bir kez varolabilir. Ancak bir değer birden fazla olabilir.
        3. Elementleri tıpkı HashSet gibi ekleme sırasına göre depolamaz. (HashSet gibi)

        */

        /*
        Set Interface ----> HashSet,LinkedHashSet, TreeSet

        Set Interface ile List Interface’in farkı
        List interface’i implemente eden classlar bir elementten birden fazla depolayabilirken,  
        Set interface’i implemente eden classlar bir elementten sadece bir tane depolarlar.

        HashSet Sınıfı

        HashSet extends AbstractSet implements Set Interface extends Collection extends Iterable

        1.HashSet elementleri "hashing" yani hash table  mekanizmasına uygun bir biçimde depolarlar
        (Her element belli bir key'e göre depolanır.)

        2.HashSet bir element'i sadece bir defa depolar.(Set Interface)

        3. Elementlerin ekleme sırasına göre depolamaz.

        LinkedHashSet Sınıfı

        LinkedHashSet extends HashSet extends AbstractSet implements Set Interface extends Collection extends Iterable

        1. LinkedHashSet hem HashTable hem de Set Interface'in LinkedList implementasyonu gibi davranır.

        2. HashSette olduğu gibi bir elementi sadece bir defa depolar.(Set Interface)

        3. Elementleri ekleme sırasına göre depolar.


        TreeSet Sınıfı

        TreeSet sınıfı NavigableSet inteface'ini implemente eder ve AbstractSet sınıfından miras alır. 
        NavigableSet interface'i de SortedSet interface inden miras alır. 

        1. Elementleri depolamak için Tree yani Ağaç yapısını kullanır.

        2. Elementleri alfabetik olarak sıralarlar.



        HashSet vs LinkedHashSet vs TreeSet

        HashSet, Hash Table mekanizmasını uyguladığı için elementler sıralı değildir. Ekleme,Çıkarma ve
        Arama metodları sabit zamanda( Time Complexity : O(1) ) çalışır. 

        TreeSet, elementleri tree yapısına yani ağaç yapısına uygun depolar. Ekleme,Çıkarma ve 
        Arama metodları O(log(n)) complexitysi ile çalışır.

        LinkedHashSet sınıfı hashtable ile linked list yapısını kullanarak elementleri depolar.Bu yüzden,
        elementler ekleme sırasına göre depolanır. Ekleme,Çıkarma ve Arama metodları 
        sabit zamanda( Time Complexity : O(1) ) çalışır. 

        */
       
        /*
        ----------------------------------------------------------------------------
        List Interface'i Implement'e Eden Classlar

        Elementleri liste halinde depolar.
        Bir element birden fazla bulunabilir.
        Elementler indeks ile tutulur.
        Elementler eklenme sırasını korur.
        Bir elemanı aramak çok yavaştır.
        Bir eleman'a indeks değeri ile ulaşmak hızlıdır.
        Listeler Collections.sort() metoduyla sıralanabilir.

        Thread İşlemlerinde Kullanılabilecek Veri Yapısı

        Vectorler ----> Çünkü bazı metodları "synchronized" anahtar kelimesiyle yazılmıştır.

        Elemanı Sadece Sona Eklediğimiz Durumlarda

        ArrayList -----> Çünkü sadece sona eklemek arraylistlerde daha hızlıdır.

        Elemanı Ortalara Ekleyeceğimiz Durumlar Varsa

        LinkedList ----> Çünkü sadece o bölgenin referansları üzerinde işlem yapılır.
        ----------------------------------------------------------------------------

        Set Interface'ini implemente eden classlar

        Bir elemanı sadece bir defa depolar.
        Bir elemanın sadece bir defa depolanmasını istiyorsak Listler(ArrayList,LinkedList vs. ) yerine kullanılabilir.
        Elemanlar listler gibi indekslenmezler.
        Bir elemanı setlerde olup olmadığını sorgulama listlere göre oldukça hızlıdır.

        Elemanların Sırası Önemli Değilse ve Sorgulama İşlemlerinin Hızlı Olması İsteniyorsa

        HashSet ---> Elemanları ekleme sırasına göre depolamaz ve bir elemanın olup olmadığını sorgulama
        hash fonksiyonuyla yapıldığı için her zaman hızlı ve sabit zamanda çalışır.

        Elemanların Eklenme Sırası Önemliyse ve Sorgulama İşlemlerinin Hızlı Olması İsteniyorsa

        LinkedHashSet ---> LinkedList ve HashSet implementasyonu gibi çalıştığı için değerleri ekleme
        sırasına göre depolar. Ayrıca elemanları sorgulama çok hızlıdır ve sabit zamanda çalışır.

        Elemanların Sıralanması Önemliyse

        TreeSet ---> Verileri ağaç yapısında depoladığı için veriler her zaman sıralıdır. Ancak bir elemanın
        var olup olmadığını sorgulama zamanı içindeki eleman sayısıyla doğru orantılıdır. (O(logn))

        Eğer kendi objelerimizi setlerde kullanmak istiyorsak hashCode() ve equals() metodlarını override etmeliyiz.

        -----------------------------------------------------------------------------------------------
        Map Interface'ini Implement Eden Classlar

        Veriler Anahtar Değer ilişkisiyle depolanır.
        Bir key'e karşılık gelen yalnızca bir değer bulunur.
        Bir key birden fazla bulunamaz.
        Bir değere bir key üzerinden erişmek çok hızlıdır.
        Değerlerin üzerinde tek tek gezinmek çok yavaştır.
        Eğer kendi objelerimizi maplerde kullanmak istiyorsak hashCode() ve equals() metodlarını override etmeliyiz.


        HashMap 

        Anahtarlar ve Değerler Sıralı Değildir.

        LinkedHashMap 

        Anahtarlar ve Değerler eklenme sırasına göre depolanır.

        TreeMap

        Anahtarlar ve Değerler "Anahtarlara Göre" Sıralı depolanır.

        --------------------------------------------------------------------------------------------
        Queue Interface'ini Implement'e eden Classlar

        LinkedList

        Eğer Queue Interface'inden bir referans ile LinkedList oluşturulursa bu linkedlist aynı zamanda bir 
        Queue gibi davranır.

        First In First Out(İlk gelen İlk Çıkar mantığıyla Çalışır) 

        PriorityQueue

        Queue Interface'ini implemente etmesine rağmen First In First Out mantığıyla çalışmaz. Değerler öncelik
        sırasına göre kuyruğun başına geçer.

        --------------------------------------------------------------------------------------------------------

        Vector Classından Extend Eden Stackler

        LIFO (Last in First Out Mantığıyla Çalışır.) Bilgisayarlarda Recursif Fonksiyonlar çalıştırılırken kullanılır.

        -------------------------------------------------------------------------------------------------------

        Kendi Objelerimizle Oluşturduğumuz bir Veri Yapısını Sıralamak

        Collections.sort() metoduyla kendi Objelerimizle oluşturduğumuz bir veri yapısını sıralamak için 
        ya Comparable Interface'ini ya da Comparator interfaceini implemente etmek zorundayız.

        -------------------------------------------------------------------------------------------------------

        Iteratorlar ve Iterable

        Bir veri yapısından iterator oluşturarak veri yapısının elemanları üzerinden kolayca gezinebiliriz.

        Aslında For Each Döngüsü kendi içinde iterator kullanır.

        O yüzden bizim de bir classımızdan oluşturduğumuz objelerin üzerinde gezinebilmemiz için Iterable Sınıfını
        implemente etmemiz ve Classımıza ait bir tane iterator class yazmamız gerekmektedir.

        -------------------------------------------------------------------------------------------------------

        */

        /*

        Queue Interface ve PriorityQueue Sınıfı

        PriorityQueue normal Queue mantığı gibi davranmaz. Elemanlar öncelik sıralarına göre yüksek öncelik kazanıp
        (
        Integerlarda en yüksek öncelik en küçük sayıda, en düşük öncelik  en büyük sayıdadır.
        Stringlerde en yüksek öncelik alfabetik olarak sözlükte en önce gelen stringte, 
        en düşük öncelik  alfabetik olarak sözlükte en son gelen stringtedir.

        )

        kuyrukta önlere geçer (Tıpkı Hastanedeki Acil Servisler Gibi). 

        add veya offer() metodları --------> Kuyruğa eleman ekler.(Önceden gördüğümüz özellikleri taşırlar.)
        clear() metodu --------> Kuyruğu Temizler.
        contains(Object o) ------> o objesi kuyruğun içindeyse true, değilse false döner.
        peek() ------> Kuyruğun başındaki elemanı döner.Eğer kuyruk boşsa null referans döner.
        poll() -----> Kuyruğun başındaki elemanı çıkartır ve değer olarak döner. Eğer kuyruk boşsa null referans döner.
        size()------> Kuyruğun içindeki eleman sayısını döner.
        
        */

        /*

        * Queue(Kuyruk) Interface'ini implemente eden LinkedList Classı FIFO(First In, First Out Mantığıyla Çalışır.) 
        * add(Eleman) ----> Elemanı Kuyruğa Ekler. Ekleyemezse Hata Fırlatır.
        * offer(Eleman) ----> Elemanı Kuyruğa Ekler. Eklerse True Döner, Ekleyemezse False Döner.
        * remove() ----> Kuyruğun en başındaki elemanı kuyruktan çıkarır. Kuyruk boşsa hata fırlatır.
        * poll() ------> Kuyruğun en başındaki elemanı kuyruktan çıkarır. Kuyruk boşsa null referans döner.
        * element() ----> Kuyruğun en başındaki elemanı döner. Kuyruk boşsa ,  hata fırlatır.
        * peek() ------> Kuyruğun en başındaki elemanı döner. Kuyruk boşsa , null referans döner.
        *

	*/

        /*

        ListIterator

        Sadece List Interface'i implemente eden classlarda kullanılır.
        next() ve previous() metodu vardır. 
        Ekstradan add() metodu bulunur.

        Iterator: 

        Set , Queue ve List Interface'i implement'e eden classlarda kullanılabilir.
        previous() metodu yoktur.

        */

        /*

        try {
            // Exception Oluşturabilecek Kodlar
        }
        
        catch(Exception_Türü e) {
            // Exception Durumunda Yapılacak İşlemler
        }

        */

