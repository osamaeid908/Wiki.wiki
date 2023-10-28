import requests
import wikipedia
import spacy

# تعريف نموذج spacy للغة العربية
nlp = spacy.load("ar")

# تعريف دالة لتحميل مقالة من ويكيبيديا
def load_wikipedia_article(title):
    article = wikipedia.page(title)
    return article.content

# تعريف دالة لترجمة مقالة من ويكيبيديا إلى لغة أخرى
def translate_wikipedia_article(title, language):
    article = load_wikipedia_article(title)
    translation = requests.get(f"https://translate.googleapis.com/translate?q={article}&target={language}").json()[0]["translatedText"]
    return translation

# تعريف دالة لتقييم ترجمة مقالة من ويكيبيديا
def evaluate_wikipedia_translation(title, language):
    article = load_wikipedia_article(title)
    translation = translate_wikipedia_article(title, language)
    doc_ar = nlp(article)
    doc_en = nlp(translation)
    f1_score = doc_ar.similarity(doc_en)
    return f1_score

# تعريف دالة لتحسين ترجمة مقالة من ويكيبيديا
def improve_wikipedia_translation(title, language):
    article = load_wikipedia_article(title)
    translation = translate_wikipedia_article(title, language)
    doc_ar = nlp(article)
    doc_en = nlp(translation)

    # تحسين الترجمة باستخدام نموذج spacy
    translation = doc_en._.predicted

    # تقييم الترجمة الجديدة
    f1_score = doc_ar.similarity(doc_en)

    # إعادة الترجمة إذا لم تكن الترجمة الجديدة أفضل من الترجمة القديمة
    if f1_score < 0.9:
        translation = translate_wikipedia_article(title, language)

    return translation

# تعريف دالة لتشغيل الأداة
def main():
    # تحديد المقالة التي تريد تحسين ترجمتها
    title = "الترجمة الآلية"
    # تحديد اللغة التي تريد ترجمة المقالة إليها
    language = "الإنجليزية"

    # تحميل المقالة الأصلية
    article = load_wikipedia_article(title)

    # ترجمة المقالة
    translation = translate_wikipedia_article(title, language)

    # تقييم الترجمة
    f1_score = evaluate_wikipedia_translation(title, language)

    # تحسين الترجمة
    improved_translation = improve_wikipedia_translation(title, language)

    # طباعة الترجمة الأصلية
    print(article)

    # طباعة الترجمة المحسنة
    print(improved_translation)

if __name__ == "__main__":
    main()
