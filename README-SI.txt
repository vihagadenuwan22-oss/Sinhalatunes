SinhalaTunes - Netlify setup (Windows 11)

1. ZIP එක Extract කරන්න.
2. GitHub account එකකට login වී අලුත් repository එකක් සාදන්න.
3. Extract කළ folder එකේ සියලුම files GitHub repository එකට upload/commit කරන්න.
4. Netlify හි Add new project > Import an existing project තෝරා GitHub repository එක connect කරන්න.
5. Build command හිස්ව තබා Publish directory ලෙස public යොදන්න. netlify.toml එක functions path එක සකසයි.
6. Netlify Site configuration > Environment variables වෙත ගොස්:
   ADMIN_PASSWORD = ඔබම තෝරාගන්නා ශක්තිමත් රහස් password එක
   ADMIN_TOKEN_SECRET = දිගු, අහඹු රහස් අගයක් (අවම වශයෙන් අකුරු/ඉලක්කම් 32ක්)
7. Save කර Deploy නැවත කරන්න.
8. Website: ඔබගේ Netlify site URL
   Admin: ඔබගේ Netlify site URL/admin.html

වැදගත්:
- මෙය Netlify Drop මඟින් පමණක් deploy කළ නොහැක; Functions සහ Netlify Blobs අවශ්‍යයි.
- Netlify Blobs භාවිතයට Netlify deploy context එකක් අවශ්‍යයි.
- Upload සීමාව 4MB. මෙය ආරම්භක demo එකකි; විශාල ගීත සඳහා වෙනත් storage/hosting සැලසුමක් අවශ්‍ය විය හැක.
- Upload කරන්නේ ඔබට බෙදාහැරීමට හිමිකම්/අවසර ඇති audio පමණි.
- Admin password සහ token secret කිසිවෙකුට ලබා නොදෙන්න.
