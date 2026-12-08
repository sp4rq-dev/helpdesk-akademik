# Stos technologiczny
 
| Warstwa | Technologia | Dlaczego |
|---|---|---|
| Frontend | React + TypeScript (Vite) | Znamy go, dużo gotowych komponentów. Jedna aplikacja dla mieszkańca i panelu obsługi. |
| Aplikacja na telefon | PWA | Działa na każdym telefonie z przeglądarki, da się dodać ikonę na ekran i dostawać powiadomienia push, bez pisania osobnych aplikacji. |
| Backend | Python + FastAPI | Python ma najlepsze biblioteki do pracy z modelami językowymi. FastAPI jest prosty, szybki i sam generuje dokumentację API (Swagger). |
| Baza danych | PostgreSQL + pgvector | Jedna baza na zwykłe dane i na wektory do wyszukiwania w regulaminie, nie trzeba osobnej bazy wektorowej. |
| Asystent AI | API modelu językowego + RAG | Nie trenujemy własnego modelu. Model dostaje fragmenty regulaminu/FAQ i odpowiada na ich podstawie. Konkretny model wybierzemy po testach (koszt, jakość po polsku). |
| Logowanie | OpenID Connect (SSO uczelni) | Studenci i pracownicy mają już konta. Do testów lokalnie Keycloak. |
| Powiadomienia | SMTP (mail) + Web Push | Mail dla każdego, push dla osób z zainstalowaną PWA. |
| Uruchamianie | Docker + Docker Compose, Nginx | Każdy w zespole ma to samo środowisko, wdrożenie na serwer to praktycznie to samo co lokalnie. |
| CI | GitHub Actions | Repo i tak jest na GitHubie. Testy i lint odpalają się przy każdym PR. |
| Testy | pytest, Vitest | Standardowe narzędzia dla Pythona i Reacta. |
 
Rozważaliśmy też Django zamiast FastAPI (ma panel admina od razu), ale do API i czatu przez
WebSocket FastAPI jest wygodniejszy. Osobną bazę wektorową (np. Qdrant) odrzuciliśmy, bo przy
kilku dokumentach akademika pgvector w zupełności wystarczy.
