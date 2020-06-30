def carici():
    lamdamax = float(input("Masukkan Nilai Lamdamax : "))
    jml_kriteria = float(input("Masukkan jumlah kriteria : "))
    hasil_ci = float((lamdamax-jml_kriteria)/(jml_kriteria-1))
    print ("Nilai CI yang diperolah adalah : ",hasil_ci)
    return hasil_ci

def caricr(a):
    print("Hasil hitung CI tadi : ",a)
    IR = float(input("Isi dengan nilai IR yang sesuai : "))
    cari_cr = a/IR
    print ("Hasil Perhitungan Konsistensi sebesar : ",cari_cr)

def main():
    nilai_ci = carici()
    hasil_cr = caricr(nilai_ci)

main()
