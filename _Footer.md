# フォーム入力

'public class LeagueForm implements Serializable {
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
'


