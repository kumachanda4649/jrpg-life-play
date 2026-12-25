このページで使っている、ほかの人が作った物

1. vosk-browser 0.0.8(Ciaran O'Reilly 氏)
   使っている場所: koe_engine.js
   ライセンス: Apache License 2.0(全文は、同じフォルダーの APACHE-2.0.txt)
   もとの場所: https://github.com/ccoreilly/vosk-browser
   変えた所:
   ・中の Worker のプログラムと WebAssembly だけを取り出し、1つの関数に包みました。
   ・端末の中にファイルをしまう仕組み(IDBFS)を使わず、メモリーの上だけで動くようにしました。
   ・その場でプログラムの文を組み立てる所を、ふつうの関数に書きかえました。
   ・ページとのやりとりの部分を、新しく書いた物に替えました。
   この中には、音声認識の Vosk と Kaldi を WebAssembly にした物が入っています。

2. vosk-model-small-ja-0.22(Alpha Cephei)
   使っている場所: model/koe_model_0.bin から koe_model_3.bin まで
   ライセンス: Apache License 2.0(全文は、同じフォルダーの APACHE-2.0.txt)
   もとの場所: https://alphacephei.com/vosk/models
   変えた所:
   ・フォルダーの名前を model に変え、固め直して、4つに分けました。
   ・この使い方では使われない言葉の並びの表(graph/Gr.fst)を、中身のない物に替えました。