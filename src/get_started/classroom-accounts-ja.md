# Classroom Account の作成

IBM Quantum&reg; Classroom Account は、教育者が学生向けに Open Plan での IBM Quantum ハードウェアへのアクセスを簡単にセットアップ・管理できる仕組みで、クレジットカード情報を入力する必要はありません。Open Plan では、28 日間のローリング期間ごとに、量子処理装置 (QPU) の使用時間 10 分に相当するリソース・ユニット (RU) が提供されます。

## 申請の送信

[こちらのフォーム](https://ibm.biz/classroom-account)に記入して、Classroom Account の申請を送信してください。

Classroom Account の申請が承認されると、32 桁のフィーチャー・コードが記載されたメールが届きます。このコードは、以下のアクティベーション手順で必要になります。

<Admonition type="caution" title="アカウント ID の送信を忘れずに">
Classroom Account が承認された場合、届いた確認メールは削除しないでください。このメールには、フィーチャー・コードに加えて、アカウントをアクティベートするために新しいアカウント ID を IBM Quantum チームに送信する手順も記載されています。**この最後のステップを完了しないと、Classroom Account はアクティベートされません。**
</Admonition>

## アカウントのアクティベート

Classroom Account の申請が承認されると、32 桁のフィーチャー・コードが記載されたメールが届きます。このメールは削除しないでください。アカウントのセットアップ後に新しいアカウント ID を送信するための重要な情報が含まれており、この送信はアクティベーションを完了するために必須のステップです。

フィーチャー・コードを入手したら、以下の手順でアクティベーションを行ってください。

<Admonition type="caution" title="クレジットカード情報は入力しないでください">
フィーチャー・コードを使用してアカウントを作成する際は、有料アカウントへのアップグレードを実際に行い、使用したサービスの料金請求を受け入れる意思がある場合を除き、IBM Cloud&reg; でクレジットカード情報を入力しないでください。
</Admonition>

1. https://cloud.ibm.com/ にアクセスします。
1. **Create account** をクリックします。Classroom Account は個人アカウントには紐付けられないため、個人の IBM Cloud アカウントをすでにお持ちの場合でも、新しいアカウントを作成する必要があります。
1. 有効なメールアドレスとパスワードを入力します。既存の IBM Cloud アカウントに関連付けられて**いない**メールアドレスを使用してください。**Next** をクリックします。
1. メールの受信トレイで 7 桁の確認コードを確認し、アカウント作成フォームに戻ります。そのコードを入力して、新しいアカウントを確認します。
1. Account notice を確認して **Continue** をクリックします。
1. Account privacy notice を確認して **Continue** をクリックします。
1. Verify identity 画面で、**Register with a code** をクリックします。
1. 確認メールに記載された 32 桁のフィーチャー・コードを **Enter code** テキスト・ボックスに入力し、**Create account** をクリックします。
1. [IBM Quantum Platform のアカウント設定](https://quantum.cloud.ibm.com/account)に移動し、Account ID (Details の下にあります) をコピーします。
1. 受け取った確認メールの手順に従ってこの ID 番号を IBM Quantum チームに送信すると、チームが Classroom Account の完全なアクティベーションを処理します。


<Admonition type="note" title="サインイン時にエラー・ページが表示される場合">
    Classroom Account を作成したものの、セットアップをすべて完了していない場合、サインインしようとするとエラー・メッセージが表示されることがあります。その場合は、[IBM Cloud サポート](https://cloud.ibm.com/unifiedsupport/cases/form)に連絡し、アカウントの再アクティベートを依頼するチケットを作成してください。
</Admonition>

## ユーザーの追加

1. まず、[IBM Quantum Platform](https://quantum.cloud.ibm.com) のヘッダーにあるアカウント・スイッチャーとリージョン・スイッチャーで、正しいアカウントとリージョンが選択されていることを確認します。
1. メインメニューから [**Access management**](https://quantum.cloud.ibm.com/users) を選択します。
1. Users タブで、「Invite user」をクリックします。
1. ユーザーのメールアドレスを入力します。複数のアドレスを同時に追加できます。
1. デフォルトでは、新しいユーザーごとにインスタンスが 1 つ割り当てられます。デフォルト設定のままにすることをお勧めします。

    インスタンス名は、ユーザーのメールアドレス (`@` 文字とドメイン名を除いた部分) に基づいて自動的に付けられます。「Instance naming schema」フィールドでは、各インスタンス名のプレフィックスをカスタマイズできます。たとえば、学生のメールアドレスが `john-doe@university.edu` で、このアカウントのプレフィックスとして `physics-101` を指定した場合、インスタンス名は `physics-101-john-doe` になります。プレフィックスを指定しない場合は、デフォルトのプレフィックス `open-student` が使用されます (`open-student-john-doe`)。
1. ユーザーには、IBM Cloud アカウントを作成してインスタンスに参加するための招待が届きます。ユーザーがアカウントを作成する際に、クレジットカード情報を入力する必要はありません。
1. ユーザーが招待を承諾してアカウントを作成すると、[IBM Quantum Platform](https://quantum.cloud.ibm.com/) に移動でき、ページ・ヘッダーのアカウント・スイッチャーに Classroom Account のインスタンスが表示されます。

## ユーザーの削除

Classroom Account からユーザーを削除するには、以下の手順に従います。

1. メインメニューから [**Access management**](https://quantum.cloud.ibm.com/users) を選択します。
1. Users タブで、該当するユーザーの行の末尾にある 3 点メニューをクリックします。
1. Remove user を選択します。アカウントからユーザーを削除するかどうかの確認プロンプトが表示されます。Remove をクリックして確定します。

## インスタンスの管理

各インスタンスでは、28 日間のローリング期間ごとに最大 10 分間の QPU 使用時間が提供されます。

Classroom Account の所有者は、[Analytics](https://quantum.cloud.ibm.com/analytics) ページで、アカウント内のすべてのインスタンスにわたるアクティビティーを確認できます。

学生ユーザーは、自分のインスタンスで実行されたワークロードのデータを確認できます。他のインスタンスのデータは確認できません。

## Classroom Account の更新

有効期限が近づいている Classroom Account を更新するには、こちらの[更新フォーム](https://ibm.biz/account-renewal)を使用して新しいフィーチャー・コードを申請してください。


