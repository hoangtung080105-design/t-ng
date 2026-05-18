import React, { useState } from 'react';
import { CheckCircle2, PlayCircle, Clock, MonitorPlay, GraduationCap, Calendar, Briefcase, Calculator, Users } from 'lucide-react';

export default function App() {
  const [showLeadForm, setShowLeadForm] = useState(false);

  return (
    <div className="font-sans text-gray-800 bg-gray-50 min-h-screen">
      {/* 1. STICKY HEADER (Giữ thanh điều hướng luôn xuất hiện) */}
      <nav className="sticky top-0 bg-white shadow-md z-50 px-6 py-4 border-b">
        <div className="max-w-7xl mx-auto w-full flex justify-between items-center">
          <div className="text-blue-700 font-extrabold text-3xl tracking-tight">DATAPOT</div>
          <div className="hidden md:flex space-x-6 font-semibold text-gray-600">
            <a href="#benefits" className="hover:text-blue-600 transition">Lợi ích</a>
            <a href="#usecases" className="hover:text-blue-600 transition">Ứng dụng thực tế</a>
            <a href="#syllabus" className="hover:text-blue-600 transition">Chương trình học</a>
          </div>
          <a href="#schedule" className="bg-blue-600 text-white px-6 py-2.5 rounded-lg font-bold hover:bg-blue-700 transition shadow-sm">
            Xem lịch học
          </a>
        </div>
      </nav>

      {/* 2. HERO SECTION (Ứng dụng PAS: Problem - Agitation - Solution) */}
      {/* Khắc phục điểm nghẽn Dropdown mã lớp của bản cũ, thay bằng Thông điệp kinh doanh */}
      <section className="bg-white py-16 px-6 md:px-12 border-b relative overflow-hidden">
        <div className="absolute top-0 right-0 -mr-20 -mt-20 w-96 h-96 rounded-full bg-blue-50 opacity-50 blur-3xl"></div>
        
        <div className="max-w-7xl mx-auto flex flex-col lg:flex-row items-center gap-12 relative z-10">
          <div className="lg:w-1/2 space-y-6">
            <div className="inline-block bg-yellow-50 text-yellow-800 px-4 py-1.5 rounded-full text-sm font-bold border border-yellow-200">
              ⭐ Microsoft Training Services Partner
            </div>
            <h1 className="text-4xl lg:text-5xl font-extrabold leading-tight text-gray-900">
              Giải phóng 80% thời gian làm việc thủ công với <span className="text-blue-600">Power Automate</span>
            </h1>
            
            <div className="space-y-3">
              <p className="text-lg text-gray-600 leading-relaxed">
                <strong className="text-red-500">Kiệt sức vì nhập liệu?</strong> Những tác vụ thủ công lặp đi lặp lại đang tước đi hàng chục giờ làm việc quý báu mỗi tuần của bạn.
              </p>
              <p className="text-lg text-gray-600 leading-relaxed">
                <strong className="text-green-600">Giải pháp:</strong> Khóa học PL-7002 giúp bạn làm chủ tự động hóa chuẩn Microsoft, tối ưu quy trình phòng ban chỉ bằng thao tác kéo thả (No-code).
              </p>
            </div>
            
            <div className="flex flex-wrap gap-4 text-sm font-medium text-gray-700 bg-gray-50 border border-gray-100 p-4 rounded-xl">
              <div className="flex items-center"><Clock className="w-4 h-4 mr-2 text-blue-500"/> 10 buổi (20 giờ)</div>
              <div className="flex items-center"><MonitorPlay className="w-4 h-4 mr-2 text-blue-500"/> Học Online</div>
              <div className="flex items-center"><GraduationCap className="w-4 h-4 mr-2 text-blue-500"/> Chứng chỉ Toàn cầu</div>
            </div>

            <div className="pt-4 flex flex-col sm:flex-row gap-6 items-start sm:items-center">
              <a href="#schedule" className="bg-blue-600 text-white px-8 py-4 rounded-xl font-bold text-lg hover:bg-blue-700 transition shadow-lg w-full sm:w-auto text-center">
                Đăng ký ngay
              </a>
              <div>
                <div className="text-sm font-semibold text-gray-500 uppercase tracking-wide">Học phí đầu tư</div>
                <div className="text-3xl font-extrabold text-red-600">7.000.000 ₫</div>
              </div>
            </div>
          </div>
          
          <div className="lg:w-1/2 w-full mt-8 lg:mt-0">
            {/* Thay thế Text Showcase khô khan bằng Visual Demo */}
            <div className="aspect-[4/3] bg-slate-900 rounded-2xl shadow-2xl overflow-hidden relative group cursor-pointer border-4 border-white">
              <img 
                src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" 
                alt="Dashboard Preview" 
                className="w-full h-full object-cover opacity-60 group-hover:opacity-40 transition"
              />
              <div className="absolute inset-0 flex flex-col items-center justify-center p-6 text-center">
                <PlayCircle className="w-20 h-20 text-white mb-4 group-hover:scale-110 transition duration-300" />
                <h3 className="font-bold text-white text-2xl drop-shadow-md">Xem Video Demo Thực Tế</h3>
                <p className="text-gray-200 mt-2 font-medium drop-shadow-md">Cách luồng tự động hóa trích xuất hóa đơn hoạt động</p>
              </div>
            </div>
            <div className="mt-6 flex items-center justify-center gap-4 text-sm text-gray-500 font-semibold">
              <span>Được tin dùng bởi nhân sự tại:</span>
              <span className="px-3 py-1 bg-gray-100 rounded-md">Toyota</span>
              <span className="px-3 py-1 bg-gray-100 rounded-md">Techcombank</span>
            </div>
          </div>
        </div>
      </section>

      {/* 3. BUSINESS USE-CASES SECTION (Giải quyết nhu cầu thấy được ROI của nhóm Non-IT) */}
      <section id="usecases" className="py-20 px-6 md:px-12 bg-gray-50">
        <div className="max-w-7xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-3xl md:text-4xl font-extrabold text-gray-900">Ứng dụng ngay vào bài toán phòng ban</h2>
            <p className="text-lg text-gray-600 mt-4 max-w-2xl mx-auto">Biến những quy trình cồng kềnh, dễ sai sót thành một hệ thống vận hành tự động, mượt mà mà không cần viết code.</p>
          </div>
          
          <div className="grid md:grid-cols-3 gap-8">
            <div className="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition duration-300">
              <div className="w-14 h-14 bg-blue-100 text-blue-600 rounded-xl flex items-center justify-center mb-6">
                <Briefcase size={28} />
              </div>
              <h3 className="font-bold text-2xl mb-4 text-gray-900">Chuỗi Cung Ứng & Mua hàng</h3>
              <ul className="space-y-3 text-gray-600">
                <li className="flex items-start"><CheckCircle2 className="w-5 h-5 mr-2 text-green-500 shrink-0"/> Tự động duyệt đơn hàng (Purchase Order)</li>
                <li className="flex items-start"><CheckCircle2 className="w-5 h-5 mr-2 text-green-500 shrink-0"/> Trích xuất dữ liệu hóa đơn (Invoice) từ Email trực tiếp vào ERP</li>
              </ul>
            </div>

            <div className="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition duration-300">
              <div className="w-14 h-14 bg-purple-100 text-purple-600 rounded-xl flex items-center justify-center mb-6">
                <Users size={28} />
              </div>
              <h3 className="font-bold text-2xl mb-4 text-gray-900">Nhân sự & Hành chính</h3>
              <ul className="space-y-3 text-gray-600">
                <li className="flex items-start"><CheckCircle2 className="w-5 h-5 mr-2 text-green-500 shrink-0"/> Xây dựng luồng tự động Onboarding nhân sự mới</li>
                <li className="flex items-start"><CheckCircle2 className="w-5 h-5 mr-2 text-green-500 shrink-0"/> Duyệt đơn xin phép và gửi thông báo nhắc nhở qua MS Teams</li>
              </ul>
            </div>

            <div className="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition duration-300">
              <div className="w-14 h-14 bg-emerald-100 text-emerald-600 rounded-xl flex items-center justify-center mb-6">
                <Calculator size={28} />
              </div>
              <h3 className="font-bold text-2xl mb-4 text-gray-900">Kế toán & Tài chính</h3>
              <ul className="space-y-3 text-gray-600">
                <li className="flex items-start"><CheckCircle2 className="w-5 h-5 mr-2 text-green-500 shrink-0"/> Tự động tổng hợp báo cáo doanh thu cuối ngày</li>
                <li className="flex items-start"><CheckCircle2 className="w-5 h-5 mr-2 text-green-500 shrink-0"/> Đồng bộ dữ liệu chi phí giữa các nền tảng tự động</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      {/* 4. SCHEDULE & REGISTRATION (Xử lý UX điểm rơi rớt khách hàng) */}
      <section id="schedule" className="py-20 px-6 md:px-12 bg-white border-t relative">
        <div className="max-w-5xl mx-auto relative z-10">
          <div className="text-center mb-12">
            <h2 className="text-3xl md:text-4xl font-extrabold text-gray-900">Lịch Khai Giảng Mới Nhất</h2>
            <p className="text-gray-600 mt-3">Chọn lớp học phù hợp với thời gian biểu của bạn</p>
          </div>
          
          <div className="bg-white rounded-2xl shadow-lg overflow-hidden border border-gray-200">
            <div className="overflow-x-auto">
              <table className="w-full text-left border-collapse min-w-max">
                <thead>
                  <tr className="bg-slate-50 text-slate-700 text-sm uppercase tracking-wider border-b border-slate-200">
                    <th className="p-5 font-bold">Mã Lớp</th>
                    <th className="p-5 font-bold">Ngày Khai Giảng</th>
                    <th className="p-5 font-bold">Lịch Học</th>
                    <th className="p-5 font-bold">Trạng Thái</th>
                    <th className="p-5 font-bold text-right">Thao Tác</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-gray-100">
                  <tr className="hover:bg-blue-50/50 transition">
                    <td className="p-5 font-extrabold text-blue-700">PL7002-14</td>
                    <td className="p-5 text-gray-800 font-medium">15/06/2026</td>
                    <td className="p-5 text-gray-600">Tối T3 - T5 (19h - 21h)</td>
                    <td className="p-5">
                      <span className="text-emerald-700 bg-emerald-100 px-3 py-1.5 rounded-full text-xs font-bold inline-flex items-center">
                        <span className="w-2 h-2 rounded-full bg-emerald-500 mr-2 animate-pulse"></span> Còn 3 chỗ
                      </span>
                    </td>
                    <td className="p-5 text-right">
                      <button className="bg-blue-600 text-white px-6 py-2.5 rounded-lg hover:bg-blue-700 text-sm font-bold shadow-sm">Giữ chỗ ngay</button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          {/* ĐỀ XUẤT ĐỘT PHÁ: Thay vì để "Đang cập nhật" làm mất khách, đổi thành Block Thu thập Lead */}
          <div className="mt-10 bg-gradient-to-r from-blue-50 to-indigo-50 border border-blue-200 p-8 rounded-2xl shadow-sm">
            {!showLeadForm ? (
              <div className="flex flex-col md:flex-row items-center justify-between gap-6">
                <div className="flex items-start gap-4">
                  <div className="bg-blue-100 p-3 rounded-full text-blue-600 shrink-0">
                    <Calendar size={24} />
                  </div>
                  <div>
                    <h3 className="text-xl font-bold text-slate-900">Lịch học chưa phù hợp với bạn?</h3>
                    <p className="text-slate-600 mt-1">Để lại thông tin, Datapot sẽ báo ngay khi có lịch học mới nhất và dành tặng bạn ưu đãi 10% học phí.</p>
                  </div>
                </div>
                <button 
                  onClick={() => setShowLeadForm(true)}
                  className="w-full md:w-auto bg-white text-blue-700 border-2 border-blue-600 px-8 py-3 rounded-xl font-bold hover:bg-blue-50 transition"
                >
                  Nhận thông báo lịch mới
                </button>
              </div>
            ) : (
              <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
                <h3 className="text-lg font-bold text-slate-900 mb-4">Nhập thông tin nhận ưu đãi</h3>
                <div className="flex flex-col sm:flex-row gap-4">
                  <input type="text" placeholder="Họ và tên" className="flex-1 px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 outline-none" />
                  <input type="email" placeholder="Email / Số điện thoại" className="flex-1 px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 outline-none" />
                  <button className="bg-blue-600 text-white px-8 py-3 rounded-lg font-bold hover:bg-blue-700 transition">Gửi thông tin</button>
                </div>
              </div>
            )}
          </div>
        </div>
      </section>
      
      {/* 5. FOOTER */}
      <footer className="bg-slate-900 text-slate-400 py-8 text-center text-sm border-t-4 border-blue-600">
        <p className="font-bold text-white mb-2 text-lg">DATAPOT - Microsoft Training Services Partner</p>
        <p className="mt-1 opacity-60">*Prototype đề xuất giải pháp Business Engineering.</p>
      </footer>
    </div>
  );
}
