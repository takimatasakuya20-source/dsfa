using { /://fortnite.com }
using { /://fortnite.com }
using { /Verse.org/Simulation }

# ゲーム開始時に動作するデバイスの定義
game_manager_device := class(creative_device):

    # UEFN上のアイテム付与装置とリンクさせる
    @editable
    ItemGranter : item_granter_device = item_granter_device{}

    # プレイヤーがスポーンした時に実行される
    OnBegin<override>()<suspends> : void =
        Print("本格フォトナ風ゲーム開始！")
        # すべてのプレイヤーを取得して初期設定
        Players := GetPlayspace().GetPlayers()
        for (Player : Players):
            if (FortCharacter := Player.GetFortCharacter[]):
                # プレイヤーが倒された時のイベントを登録
                FortCharacter.EliminatedEvent().Subscribe(OnPlayerEliminated)

    # プレイヤーが撃破された時の処理
    OnPlayerEliminated(Result : elimination_result) : void =
        if (Eliminator := Result.EliminatingCharacter?):
            Print("敵を倒しました！アイテムを付与します。")
            # 倒したプレイヤーに武器を渡す
            if (Agent := Eliminator.GetAgent[]):
                ItemGranter.GrantItem(Agent)
