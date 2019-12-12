## 개발 플랫폼 선정 
 language : c++
 GUI : QT 5.12
## 선정이유 
1. 익숙함
2. 구글 Api 사용법을 숙지함으로써 추후 Qt + OAuth 인증하기 위한 개발 개념을 숙지하도록함.
3. 나중에 구글 드라이브 파일 업로드 기능등을 사용하는데 유효할것 같음

## 개발 기능 정리
1. 구글 api 
2. QOAuth class 공부 (https://www.qt.io/blog/2017/01/25/connecting-qt-application-google-services-using-oauth-2-0)


**### 개발 중단**

**아래의 코드로 개발 및 테스트를 진행하였다.**
**QOAuth2AuthorizationCodeFlow + QOAuth2AuthorizationCodeFlow 동작법을 숙지가 생각보다 쉽지 않음.**
**또한 모든 Api를 직접 다 구현해야하는 불편함.**

**그래서 c#로 개발플랫폼 변경 하도록 결정**
`
class TestQOAuthHttpServerReplyHandler : public QOAuthHttpServerReplyHandler
{
	Q_OBJECT
public:
	explicit TestQOAuthHttpServerReplyHandler(QObject *parent = nullptr);
	explicit TestQOAuthHttpServerReplyHandler(quint16 port, QObject *parent = nullptr);
	explicit TestQOAuthHttpServerReplyHandler(const QHostAddress &address, quint16 port,
		QObject *parent = nullptr);

	~TestQOAuthHttpServerReplyHandler();

	QString callback() const override;
};


class GoogleGateway : public QObject
{
	Q_OBJECT

public:
	GoogleGateway()
	{
		this->google = new QOAuth2AuthorizationCodeFlow(this);
		this->google->setScope("email");

		connect(this->google, &QOAuth2AuthorizationCodeFlow::authorizeWithBrowser, &QDesktopServices::openUrl);

		QByteArray val;
		QFile file;
		file.setFileName(QDir::toNativeSeparators("c:\\credentials.json"));
		if (file.open(QIODevice::ReadOnly | QIODevice::Text))
		{
			val = file.readAll();
			file.close();
		}

		QJsonDocument document = QJsonDocument::fromJson(val);
		QJsonObject object = document.object();
		const auto settingsObject = object["web"].toObject();
		const QUrl authUri(settingsObject["auth_uri"].toString());
		const auto clientId = settingsObject["client_id"].toString();
		const QUrl tokenUri(settingsObject["token_uri"].toString());
		const auto clientSecret(settingsObject["client_secret"].toString());

		const auto redirectUris = settingsObject["redirect_uris"].toArray();
		const QUrl redirectUri(redirectUris[0].toString());
		std::cout << redirectUri.toString().toStdString().c_str() << std::endl;
		const auto port = static_cast<quint16>(redirectUri.port());


		this->google->setAuthorizationUrl(authUri);
		this->google->setClientIdentifier(clientId);
		this->google->setAccessTokenUrl(tokenUri);
		this->google->setClientIdentifierSharedKey(clientSecret);

		auto replyHandler = new QOAuthHttpServerReplyHandler(port, this);
		this->google->setReplyHandler(replyHandler);
		this->google->grant();

		connect(this->google, &QOAuth2AuthorizationCodeFlow::granted, [=]() {
			qDebug() << __FUNCTION__ << __LINE__ << "Access Granted!";
			auto reply = this->google->get(QUrl("https://www.googleapis.com/plus/v1/people/me"));
			connect(reply, &QNetworkReply::finished, [reply]() {
				qDebug() << "REQUEST FINISHED. Error? " << (reply->error() != QNetworkReply::NoError);
				qDebug() << reply->readAll();
			});
		});
	}
	


private:
	QOAuth2AuthorizationCodeFlow * google;
};

`
