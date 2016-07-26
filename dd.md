package com.sist;
/*
 * java.lang 패키지 : 일반 자바에서 주로 사용되는 클래스(import 생략)
 * 		- Object 클래스 : 모든 클래스의 상위클래스에 해당
 * 			기능
 * 			1) finalize() : 소멸자(객체 메모리 해제)
 * 			2) toString() : 모든 객체값을 문자열화
 * 			3) clone() : 기존의 객체를 복제하는 기능
 * 		- System 클래스
 * 			o 시스템 프러퍼티 읽기(getProperty())
 * 			: JVM이 시작할때 자동 설정되는 시스템 속성값
*/
public class LibraryClass6_1 {
	public static void main(String[] args) {
		String osName=System.getProperty("os.name");
		String userName = System.getProperty("user.name");
		String userHome = System.getProperty("user.home");
		
		System.out.println("운영체제 이름 : "+osName);
		System.out.println("사용자 이름 : "+userName);
		System.out.println("사용자 디렉토리 : "+userName);
		System.out.println("-------------------------------");
		System.out.println("[ key ]          value");
		System.out.println("-------------------------------");
		
		System.getProperties();
	}
}
