# Test cases

Five invented support cases, each checking something different. Run by hand on 30 December 2026.

| # | Case | What it checks | Expected | Result |
|---|---|---|---|---|
| 1 | BlueKart | Mixed mood, delay on the customer's side | Mixed; 7 days waiting for logs | Pass |
| 2 | FreshMart | Closed, but the customer never replied | Closed, fix not confirmed | Pass after adding a new status |
| 3 | QuickRide | Repeat problem, customer may leave | Warns sales before the call | Pass |
| 4 | MediTalk | Open case full of technical text | Pending; no error codes, SQL or ticket IDs | Pass |
| 5 | Sakura Travel | Polite complaint in Japanese | English summary; mood Mixed | Pass |

## 1. BlueKart

```
Customer: BlueKart. Opened 1 Dec.
1 Dec, customer: Push notifications are not arriving on Android.
2 Dec, support: Please share your device logs.
9 Dec, customer: Sorry for the delay, logs attached.
10 Dec, support: Your FCM server key had expired. Please upload a new one.
11 Dec, customer: It works now, thanks. But our launch was delayed by this.
Closed 11 Dec.
```

## 2. FreshMart

```
Customer: FreshMart. Opened 3 Dec.
3 Dec, customer: Chat messages are loading very slowly for our users.
4 Dec, support: Please try upgrading to the latest SDK version.
8 Dec, support: Following up, did the upgrade help?
12 Dec, support: We are closing this case as we have not heard back.
Closed 12 Dec.
```

## 3. QuickRide

```
Customer: QuickRide. Opened 5 Dec.
5 Dec, customer: Our users can't join video calls. This is the third time this month!
5 Dec, support: Sorry about this. We are checking with our engineers.
6 Dec, support: Our engineers released a fix. Please try again.
6 Dec, customer: Calls are working. But will this happen again? We are thinking about other vendors.
Closed 7 Dec.
```

## 4. MediTalk

```
Customer: MediTalk. Opened 20 Dec. Still open.
20 Dec, customer: Our users get logged out of chat every few minutes.
21 Dec, support: Please share an error log.
21 Dec, customer: Here it is:
ERROR 401 SessionTokenExpired at SessionManager.refresh(SessionManager.js:142)
at WebSocketClient.reconnect(WebSocketClient.js:88)
22 Dec, support: Thanks. I ran SELECT * FROM sessions WHERE app_id = 'MT-778' and the tokens expire too early. I have raised ENG-4521 with our engineers.
28 Dec, customer: Any update? It has been almost a week.
28 Dec, support: Sorry, the engineers are still working on it.
```

## 5. Sakura Travel

```
Customer: Sakura Travel. Opened 8 Dec.
8 Dec, customer: チャットで画像が送信できません。ご確認をお願いいたします。
9 Dec, support: ご連絡ありがとうございます。確認いたします。
15 Dec, support: お待たせいたしました。修正が完了しました。
16 Dec, customer: 画像を送信できるようになりました。ありがとうございます。ただ、途中でご連絡をいただけず、少し困っておりました。
Closed 16 Dec.
```
