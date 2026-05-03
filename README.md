import { useMemo, useState, useEffect } from 'react';
// Ready for Vite + Tailwind Deploy

export default function App() {
  const [history, setHistory] = useState<string[]>([]);
  const [saved, setSaved] = useState<string[]>([]);
  const [dark, setDark] = useState(false);
  const [input, setInput] = useState('94709');
  const [lottoType, setLottoType] = useState('ลาว');

  useEffect(() => {
    const stored = typeof window !== 'undefined' ? localStorage.getItem('theme') : null;
    setDark(stored === 'dark');
  }, []);

  useEffect(() => {
    if (typeof window !== 'undefined') {
      document.documentElement.classList.toggle('dark', dark);
      localStorage.setItem('theme', dark ? 'dark' : 'light');
    }
  }, [dark]);

  useEffect(() => {
    setHistory(['94709', '12856', '44016', '78520', '66314']);
  }, []);

  const nums = input.replace(/\D/g, '').slice(0, 5).split('').filter(Boolean).map(Number);

  const stats = useMemo(() => {
    const freq = Array(10).fill(0);
    nums.forEach((n) => freq[n]++);
    const sorted = [...Array(10).keys()].sort((a, b) => freq[b] - freq[a] || a - b);
    const pairs: string[] = [];

    for (let i = 0; i < nums.length; i++) {
      for (let j = i + 1; j < nums.length; j++) {
        pairs.push(`${nums[i]}${nums[j]}`);
      }
    }

    return {
      top: sorted.slice(0, 5),
      pairs: pairs.slice(0, 6),
      sum: nums.reduce((a, b) => a + b, 0),
    };
  }, [input]);

  const lottoTabs = ['ลาว', 'ไทย', 'ฮานอย', 'มาเลย์', 'นิเคอิ', 'VIP'];

  return (
    <div className='p-6 font-sans bg-gray-100 min-h-screen dark:bg-gray-900 dark:text-white transition-all duration-500'>
      <div className='flex items-center justify-between mb-4'>
        <h1 className='text-3xl font-bold text-emerald-700 dark:text-emerald-400'>LOTTO</h1>
        <button
          onClick={() => setDark(!dark)}
          className='p-1 rounded-full transition-all duration-300 active:scale-95'
          aria-label='Toggle theme'
        >
          <div className={`w-14 h-8 relative flex items-center rounded-full px-1 transition-all duration-300 ${dark ? 'bg-green-500' : 'bg-zinc-300'}`}>
            <div className={`absolute w-6 h-6 bg-white rounded-full shadow transform transition-all duration-300 ${dark ? 'translate-x-6' : 'translate-x-0'}`} />
          </div>
        </button>
      </div>

      <p className='mb-4 text-gray-600 dark:text-gray-300'>Production-ready lottery analytics platform with monetization modules.</p>

      <div className='flex gap-2 overflow-x-auto pb-2 mb-4'>
        {lottoTabs.map((item) => (
          <button
            key={item}
            onClick={() => setLottoType(item)}
            className={`px-4 py-2 whitespace-nowrap rounded-full text-sm font-bold transition-all ${lottoType === item ? 'bg-emerald-600 text-white' : 'bg-white dark:bg-gray-800 text-gray-700 dark:text-white shadow'}`}
          >
            {item}
          </button>
        ))}
      </div>

      <div className='grid grid-cols-2 gap-4'>
        <div className='col-span-2 bg-gradient-to-r from-emerald-600 to-teal-500 text-white rounded-2xl p-4 shadow'>
          <div className='text-2xl font-bold'>สมาชิก VIP</div>
          <div className='text-sm opacity-90 mt-1'>ปลดล็อกสูตรแม่นยำ / AI ขั้นสูง / สถิติย้อนหลัง</div>
          <button className='mt-3 bg-white text-emerald-700 px-4 py-2 rounded-xl font-bold'>สมัคร 299฿ / เดือน</button>
        </div>

        {['วิเคราะห์เลข', 'สรุปเลขงวดนี้', 'จับ 5 รวม', 'ชน P27 x สูตรจริง', 'บน/ล่าง', 'หัวแถว Top3', 'ภาพรวมเลขเด่น', 'เด่นคู่'].map((x) => (
          <div key={x} className='bg-white dark:bg-gray-800 rounded-2xl shadow p-4'>
            <div className='font-bold text-lg'>{x}</div>
            <div className='mt-3 text-sm text-emerald-700 dark:text-emerald-400'>เปิดดูข้อมูลเต็ม</div>
          </div>
        ))}
      </div>

      <div className='mt-6 bg-white dark:bg-gray-800 rounded-2xl p-4 shadow'>
        <div className='font-bold text-lg'>รายได้วันนี้</div>
        <div className='text-4xl font-bold text-emerald-600 mt-2'>฿12,450</div>
        <div className='text-sm text-gray-500'>สมาชิกใหม่ 17 คน</div>
      </div>

      <div className='mt-8 bg-white dark:bg-gray-800 rounded-2xl p-4 shadow'>
        <div className='text-xl font-bold text-emerald-700 dark:text-emerald-400'>{lottoType}พัฒนา</div>
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          className='mt-4 w-full border rounded-xl p-3 text-center text-3xl font-bold text-black'
        />
        <button
          onClick={() => setSaved((s) => [input, ...s.slice(0, 9)])}
          className='mt-4 w-full bg-emerald-600 text-white py-3 rounded-2xl'
        >
          วิเคราะห์ / บันทึก
        </button>

        <div className='mt-4'>
          <div className='font-bold'>เลขเด่น:</div>
          <div className='flex gap-2 mt-2 flex-wrap'>
            {stats.top.map((n) => (
              <span key={n} className='px-3 py-1 bg-emerald-100 text-black rounded-full'>{n}</span>
            ))}
          </div>
        </div>

        <div className='mt-4'>
          <div className='font-bold'>คู่แนะนำ:</div>
          <div className='grid grid-cols-3 gap-2 mt-2'>
            {stats.pairs.map((p) => (
              <div key={p} className='bg-emerald-600 text-white rounded-xl p-2 text-center'>{p}</div>
            ))}
          </div>
        </div>

        <div className='mt-4 text-sm text-gray-600 dark:text-gray-300'>ผลรวมเลข: {stats.sum}</div>

        <div className='mt-6'>
          <div className='font-bold'>ผลย้อนหลัง</div>
          <div className='flex gap-2 flex-wrap mt-2'>
            {history.map((h, i) => (
              <span key={`${h}-${i}`} className='px-3 py-1 bg-gray-100 text-black rounded-full'>{h}</span>
            ))}
          </div>
        </div>

        <div className='mt-6'>
          <div className='font-bold'>รายการที่บันทึก</div>
          <div className='flex gap-2 flex-wrap mt-2'>
            {saved.map((h, i) => (
              <span key={`${h}-${i}`} className='px-3 py-1 bg-emerald-100 text-black rounded-full'>{h}</span>
            ))}
          </div>
        </div>
      </div>

      <div className='mt-10 bg-white dark:bg-gray-800 rounded-2xl p-6 shadow'>
        <div className='text-2xl font-bold text-emerald-700 dark:text-emerald-400 mb-4'>Admin Panel / ระบบหลังบ้าน</div>
        <div className='grid grid-cols-2 gap-4'>
          {[
            ['Members / สมาชิก', 'Manage users, VIP status'],
            ['Revenue / รายได้', 'Daily / Monthly analytics'],
            ['Predictions / สูตรเลข', 'Post daily numbers'],
            ['Settings / ตั้งค่า', 'Theme, pricing, banners'],
          ].map(([title, desc]) => (
            <div key={title} className='bg-gray-100 dark:bg-gray-700 rounded-xl p-4'>
              <div className='font-bold'>{title}</div>
              <div className='text-sm text-gray-500 dark:text-gray-300'>{desc}</div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
