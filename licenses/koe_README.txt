このページで使っている、ほかの人が作った物

1. vosk-browser 0.0.8(Ciaran O'Reilly 氏)
   使っている場所: koe_engine.js
   ライセンス: Apache License 2.0(全文は、同じフォルダーの koe_APACHE-2.0.txt)
   著作権の表示(NOTICE): 全文は、同じフォルダーの koe_NOTICE.txt
   もとの場所: https://github.com/ccoreilly/vosk-browser
   変えた所:
   ・中の Worker のプログラムと WebAssembly だけを取り出し、1つの関数に包みました。
   ・端末の中にファイルをしまう仕組み(IDBFS)を使わず、メモリーの上だけで動くようにしました。
   ・その場でプログラムの文を組み立てる所を、ふつうの関数に書きかえました。
   ・ページとのやりとりの部分を、新しく書いた物に替えました。
   この中には、音声認識の Vosk と Kaldi を WebAssembly にした物と、次の部品が入っています。

   OpenFst 1.8.0
     ライセンス: Apache License 2.0(全文は、同じフォルダーの koe_APACHE-2.0.txt)
     もとの場所: https://www.openfst.org/
   CLAPACK
     ライセンス: 修正BSDライセンス
     全文は、同じフォルダーの koe_CLAPACK.txt
     一緒に付いている libf2c の著作権の表示は、同じフォルダーの koe_libf2c.txt
     もとの場所: https://www.netlib.org/clapack/
   clapack-wasm(INRIA の Mathieu Hu 氏ほか)
     ライセンス: Apache License 2.0(全文は、同じフォルダーの koe_APACHE-2.0.txt)
     もとの場所: https://gitlab.inria.fr/kaldi.web/clapack-wasm
   libarchive 3.5.1(Tim Kientzle 氏ほか)
     ライセンス: BSDライセンス
     全文は、同じフォルダーの koe_libarchive.txt
     もとの場所: https://www.libarchive.org/
   zlib(Jean-loup Gailly 氏、Mark Adler 氏)
     ライセンス: zlib License
     もとの場所: https://zlib.net/
   Emscripten(Emscripten authors)
     ライセンス: MIT License と NCSA License
     全文は、同じフォルダーの koe_Emscripten.txt
     もとの場所: https://emscripten.org/
   musl(Rich Felker 氏ほか)
     ライセンス: MIT License(文は、同じフォルダーの koe_NOTICE.txt)
     もとの場所: https://musl.libc.org/

2. vosk-model-small-ja-0.22(Alpha Cephei)
   使っている場所: model/koe_model_0.bin から koe_model_3.bin まで
   ライセンス: Apache License 2.0(全文は、同じフォルダーの koe_APACHE-2.0.txt)
   もとの場所: https://alphacephei.com/vosk/models
   変えた所:
   ・フォルダーの名前を model に変え、固め直して、4つに分けました。
   ・この使い方では使われない言葉の並びの表(graph/Gr.fst)を、中身のない物に替えました。
