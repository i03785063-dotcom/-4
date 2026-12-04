
import streamlit as st
import pandas as pd

with st.container(border=True, key="booking"):

    st.title("Мое путешествие")

    country = st.selectbox(
        "Куда ты хочешь полететь?",
        ["Франция", "Италия", "Турция", "Испания"]
    )

    # Города для карты
    cities = {
        "Франция": [[48.8566, 2.3522]],
        "Италия": [[41.8919, 12.5113]],
        "Турция": [[41.01, 28.96]],
        "Испания": [[40.4168, -3.7038]]
    }

    map_data = pd.DataFrame(
        cities[country],
        columns=["lat", "lon"]
    )

    st.map(map_data)

    budget = st.slider(
        "Какой у тебя бюджет?",
        10000,
        500000,
        100000,
        5000
    )

    if budget < 100000:
        level = "Эконом"
    elif budget > 300000:
        level = "Люкс"
    else:
        level = "Комфорт"

    type_of_trip = st.selectbox(
        "Какой тип отдыха предпочитаешь?",
        ["🏖️ Море", "🏛️ История", "🍽️ Еда",
         "🥾 Туризм", "🌿 Природа"]
    )

    if st.button("Показать"):

        st.info(f"{country} | {type_of_trip} | {level}")

        if country == "Франция":

            if type_of_trip == "🍽️ Еда":
                st.success("🥐 Французская кухня: луковый суп, утка, киш Лорен и крем-брюле.")

            elif type_of_trip == "🏖️ Море":
                st.success("🌊 Морской отдых: Ницца, Канны и Лазурный берег.")

            elif type_of_trip == "🏛️ История":
                st.success("🏰 История: замки Луары, Мон-Сен-Мишель и музеи Парижа.")

            elif type_of_trip == "🥾 Туризм":
                st.success("🥾 Туризм: Монблан, Прованс и ущелье Вердон.")

            elif type_of_trip == "🌿 Природа":
                st.success("🌿 Природа: Альпы, леса Прованса и национальные парки.")

        elif country == "Италия":

            if type_of_trip == "🍽️ Еда":
                st.success("🍕 Итальянская кухня: пицца, паста, лазанья и джелато.")

            elif type_of_trip == "🏖️ Море":
                st.success("🌊 Морской отдых: Сардиния и Амальфитанское побережье.")

            elif type_of_trip == "🏛️ История":
                st.success("🏛️ История: Рим, Колизей и Флоренция.")

            elif type_of_trip == "🥾 Туризм":
                st.success("🥾 Туризм: Доломитовые Альпы и горные тропы.")

            elif type_of_trip == "🌿 Природа":
                st.success("🌿 Природа: озеро Комо и национальные парки.")

        elif country == "Турция":

            if type_of_trip == "🍽️ Еда":
                st.success("🥙 Турецкая кухня: кебаб, пиде, баклава и чай.")

            elif type_of_trip == "🏖️ Море":
                st.success("🌊 Морской отдых: Анталья, Бодрум и Олюдениз.")

            elif type_of_trip == "🏛️ История":
                st.success("🏰 История: Стамбул, Эфес и Памуккале.")

            elif type_of_trip == "🥾 Туризм":
                st.success("🥾 Туризм: Ликийская тропа и Каппадокия.")

            elif type_of_trip == "🌿 Природа":
                st.success("🌿 Природа: водопады Дюден, Каппадокия и горы Тавр.")

        elif country == "Испания":

            if type_of_trip == "🍽️ Еда":
                st.success("🥘 Испанская кухня: паэлья, тапас, чуррос и гаспачо.")

            elif type_of_trip == "🏖️ Море":
                st.success("🌊 Морской отдых: Барселона, Майорка и Коста-Брава.")

            elif type_of_trip == "🏛️ История":
                st.success("🏰 История: дворец Альгамбра, Саграда Фамилия и Мадрид.")

            elif type_of_trip == "🥾 Туризм":
                st.success("🥾 Туризм: горы Пиренеи и путь Сантьяго.")

            elif type_of_trip == "🌿 Природа":
                st.success("🌿 Природа: Канарские острова, Тейде и Сьерра-Невада.")

        st.subheader("🌟 Что дальше?")

        col1, col2 = st.columns(2)

        with col1:
            st.link_button(
                "🏨 Подобрать отель",
                "https://ostrovok.ru/hotel/",
                use_container_width=True
            )

        with col2:
            st.link_button(
                "✈️ Подобрать маршрут",
                "https://www.aviasales.ru/",
                use_container_width=True
            )
