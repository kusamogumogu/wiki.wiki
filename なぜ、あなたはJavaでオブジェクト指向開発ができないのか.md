# なぜ、あなたはJavaでオブジェクト指向開発ができないのか
ソフトウェアとは、私たちが現実世界で行うことをコンピュータに肩代わりさせたものである。
ソフトウェアを作成するためにはプログラミングという作業をする。
プログラミングにおいて私たちは、以下の3つの段階を踏まなければならない。
1. コンピュータに行わせたいことを理解する
2. 理解したことを説明できるレベルまでなる
3. コンピュータに分かる言語に翻訳する

このように、プログラミングとはコンピュータという私たちの言葉が伝わらない相手に対して、物事の手順を説明（しかも、わかりにくいものをわかりやすく）することであり、非常に高度な作業えあるといえる。

SimpleJanken.java
```
package objectOriented;

public class SimpleJanken {

    //ジャンケンの出す手を表す定数
    public static final int STONE = 0;
    public static final int SCISSORS = 1;
    public static final int PAPER = 2;

    public static void main(String[] args) {
        int player1WinCount = 0;
        int player2WinCount = 0;
//    ①プログラムが開始したことを表示する
//    プログラム開始メッセージを表示する

        System.out.println("【ジャンケン開始】\n");

//    ⑥勝負した回数を加算する
//    ⑥３回勝負が終わったか？

        for (int cnt = 0; cnt < 3; cnt++) {

            double randomNum = 0;
//    ②プレイヤー１が何を出すか決める
            int player1Hand = 0;
            randomNum = Math.random() * 3;
            if (randomNum < 1) {
                player1Hand = STONE;
                System.out.println("グー");
            } else if (randomNum < 2) {
                player1Hand = SCISSORS;
                System.out.println("チョキ");
            } else if (randomNum < 3) {
                player1Hand = PAPER;
                System.out.println("パー");
            }

            //    ③プレイヤー2が何を出すか決める
            int player2Hand = 0;
            randomNum = Math.random() * 3;
            if (randomNum < 1) {
                player2Hand = STONE;
                System.out.println("グー");
            } else if (randomNum < 2) {
                player2Hand = SCISSORS;
                System.out.println("チョキ");
            } else if (randomNum < 3) {
                player2Hand = PAPER;
                System.out.println("パー");
            }

            //④どちらが勝ちかを判定し、結果を表示する、
            if ((player1Hand == STONE && player2Hand == SCISSORS)
                    || (player1Hand == SCISSORS && player2Hand == PAPER)
                    || (player1Hand == PAPER && player2Hand == STONE)) {
                //⑤プレイヤー１の勝った回数を加算する
                player1WinCount++;
                System.out.println("\nプレイヤー1が勝ちました！\n");
            }

            else if ((player2Hand == STONE && player1Hand == SCISSORS)
                    || (player2Hand == SCISSORS && player1Hand == PAPER)
                    || (player2Hand == PAPER && player1Hand == STONE)) {
                //⑤プレイヤー2の勝った回数を加算する
                player2WinCount++;
                System.out.println("\nプレイヤー2が勝ちました！\n");
            }

            else {
                System.out.println("\n引き分けです！\n");
            }
        }
//⑧最終的な勝者を判定し、画面に表示する
        System.out.println("【ジャンケン終了】\n");

        if (player1WinCount > player2WinCount) {
            System.out.println(player1WinCount + "対" + player2WinCount + "でプレイヤー１の勝ちです！\n");
        } else if (player2WinCount > player1WinCount) {
            System.out.println(player1WinCount + "対" + player2WinCount + "でプレイヤー２の勝ちです！\n");
        } else if (player1WinCount == player2WinCount) {
            System.out.println(player1WinCount + "対" + player2WinCount + "で引き分けです！\n");
        }
    }
}

```

Player.java
```
package objectOriented;

public class Plyer {
    public static final int STONE = 0;
    public static final int SCISSORS = 1;
    public static final int PAPER = 2;

    /**　プレイヤ―の名前　*/
    private String name_;

    /**　プレイヤ―の勝った回数　*/
    private int winCount_ = 0;

    /**
     * プレイヤークラスのコンストラクタ。
     *
     * @param name
     */
    public Plyer(String name){
        name_ = name;
    }

    /**
     * ジャンケンの手を出す。
     *
     * @return ジャンケンの手
     */
    public int showHand(){
        int playerHand = 0;
        double randomNum = Math.random() * 3;
        if (randomNum < 1) {
            playerHand = STONE;
        } else if (randomNum < 2) {
            playerHand = SCISSORS;
        } else if (randomNum < 3) {
            playerHand = PAPER;
        }
        return playerHand;
    }

    /**
     * 審判から勝敗を聞く
     *
     * @param result true:勝ち, false:負け
     */
    public void notifyResult(boolean result){
        if(result){
            winCount_++;
        }
    }

    /**
     * 自分の勝った回数を答える。
     *
     * @return 勝った回数
     */
    public int getWinCount(){
        return winCount_;
    }

    /**
     * 自分の名前を答える。
     *
     * @return 名前
     */
    public String getName_() {
        return name_;
    }
}
```