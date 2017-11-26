# フォーム入力処理クラス”FormSetter”
* requestからbeanへの面倒な詰め替え作業を1つのメソッドで完結
* 作成するBeanのフィールド名とリクエストのパラメータ名を一致させるだけ
* アノテーションでバリデーションも指定可能。エラーメッセージも自由に設定できる。
## 利用例
### 1.フォーム入力を受け付けるBean
* フィールド:"league_name"
* 利用入力規則①："NotNull"（当該項目の未入力をチェック）
* 利用入力規則②："Length"(当該項目の文字数をチェック)
	
		public class LeagueForm implements Serializable {
		    /**
		     * リーグ名
		     */
			@NotNull(msg = "リーグ名が設定されていません。")
			@Length(maxLength = 100, minLength = 1, msg = "リーグ名は1文字以上、100文字以下です。")
			private String league_name;
			/**
			 * リーグ名を取得します。
			 * @return リーグ名
			 */
			public String getLeague_name() {
			    return league_name;
			}
			/**
			 * リーグ名を設定します。
			 * @param league_name リーグ名
			 */
			public void setLeague_name(String league_name) {
			    this.league_name = league_name;
			}
			@Override
			public String toString() {
				return "LeagueForm [league_name=" + league_name + "]";
			}
		}	
### 2.入力フォーム用のJSPページ
* テキストフォームのnameを1.のフォームのフィールド名を同じ"league_name"に設定

		<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
		<%@ taglib prefix="c"  uri="http://java.sun.com/jsp/jstl/core"%>
		<%@ taglib prefix="fmt"  uri="http://java.sun.com/jsp/jstl/fmt"%>
		<!DOCTYPE html>
		<html>
		<head>
		<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
		<title>リーグを作成する</title>
		</head>
		<body>
			<h1>リーグを作成する</h1>
			<form action="<c:out value="${requestScope.create}"/>" method="post">
				<input type="hidden"  name="action" value="back">
				<input type="submit" value="戻る">
			</form>
		
			<div>
				<c:forEach items="${requestScope.errorMessageList}" var="errorMessage" varStatus="status">
					<p><c:out value="${pageScope.errorMessage }"></c:out>
		
				</c:forEach>
			
			</div>
		
			<div>
			<form action="<c:out value="${requestScope.create}"/>" method="post">
		
				<input type="hidden" name="action" value="createLeague">
				<input type="text" name="league_name" >
				<input type="submit" value="作成する">
		
			</form>
			</div>
		</body>
		</html>
### 3.入力フォームの情報をFormSetterを用いてFormに移し替え
* FormSetterをimportして、setFormWithValidationメソッドを利用すればrequestからbeanへの移し替えは完了。
* 入力チェックも同時に実行し、エラーメッセージリストとして返却。

		import beanForWebServlet.presentation.FormSetter;
		LeagueForm leagueForm = new LeagueForm();
		List<String> errorMessageList = new ArrayList<String>();
		try {
	
			errorMessageList = FormSetter.setFormWithValidation(request,
					leagueForm);
		}catch(ClassNotFoundException | SetterMethodException | GetterMethodException e){
				
		}

