Welcome to the kdv-otomatik-ve-mauel-hesaplama wiki!
import java.util.Scanner;

public class neu1 {
    public static void main(String[] args) {
    /*  (Not : KDV tutarını 18% olarak alın)
KDV'siz Fiyat = 10;
KDV'li Fiyat = 11.8;
KDV tutarı = 1.8;
Eğer girilen tutar 0 ve 1000 TL arasında ise KDV oranı %18 ,
 tutar 1000 TL'den büyük ise KDV oranını %8 olarak KDV tutarı hesaplayan programı yazınız. */
double kdt,kdf,ana;
Scanner k=new Scanner(System.in);
System.out.print("MALİYET:");
ana=k.nextDouble();
 double kdv = (ana>0 && 1000>=ana) ? 0.18 : 0.08;
 kdt=(kdv*ana);
 System.out.println("KDV TUTARI:"+kdt);
 kdf=kdt+ana;
 System.out.println("TOPLAM TUTAR:"+kdf);