## 제목
여기는 본문

* 리스트 1
* 리스트 2


> 구구단

```
package pj1;

import java.util.Scanner;

public class gugudan {

	public static void main(String[] args) {
		
		Scanner sc = new Scanner(System.in);
		System.out.println("숫자를 입력하세요");
		int x = sc.nextInt();
		
		for (int i = 1; i <= 9; i++) {
			System.out.println(x + " x " + i + " = " + x*i );
		}
	}
}

```