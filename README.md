# Beh-macro
Macro GRATIS BR para fortnite
Baixe no assets

aqui esta o codigo inteiro do macro:

using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.IO;
using System.Runtime;
using System.Runtime.InteropServices;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Windows.Forms;
using Font = System.Drawing.Font;
using Application = System.Windows.Forms.Application;

namespace drag_clique_que_vai_dar_certa
{
    public class AppSettings
    {
        public string Language { get; set; } = "en";
        public int? MainWindowX { get; set; }
        public int? MainWindowY { get; set; }
        public List<PopupState> PopupPositions { get; set; } = new List<PopupState>();
        public bool DragEnabled { get; set; }
        public bool SingleEnabled { get; set; }
        public bool DoubleEnabled { get; set; }
        public bool BuildEnabled { get; set; }
        public bool WalkEnabled { get; set; }
        public bool GhostEnabled { get; set; }
        public bool SprintEnabled { get; set; }
        public bool PumpEnabled { get; set; }
        public int ActionKey { get; set; } = (int)Keys.None;
        public int ConfirmEditKey { get; set; } = (int)Keys.None;
        public bool OnlyInFortnite { get; set; }
        public bool CloseWhenFortniteCloses { get; set; }
        public int MenuKey { get; set; } = (int)Keys.None;
        public int SingleEditKey { get; set; } = (int)Keys.None;
        public int DoubleEditKey { get; set; } = (int)Keys.None;
        public int KillKey { get; set; } = (int)Keys.None;
        public int HideKey { get; set; } = (int)Keys.None;

        public bool HideFromTaskbar { get; set; } = false;
        public bool MoveTabsTogether { get; set; } = false;
        public string Theme { get; set; } = "Light";
        public List<TabState> Tabs { get; set; } = new List<TabState>();
        public int BaseDelayMs { get; set; } = 0;
        public int SpinWindowMs { get; set; } = 150;
        public bool RapidTrigger { get; set; } = false;
        public bool CrosshairPrecision { get; set; } = false;
        public int TargetFps { get; set; } = 144;
        public int PumpKey { get; set; } = (int)Keys.None;
        public int PumpToggleKey { get; set; } = (int)Keys.None;
        public int PumpDelayMs { get; set; } = 0;
        public int SprintKey { get; set; } = (int)Keys.None;
        public int SprintToggleKey { get; set; } = (int)Keys.None;
        public int SprintDelayMs { get; set; } = 0;
        public int BuildKey { get; set; } = (int)Keys.None;
        public int BuildDelayMs { get; set; } = 0;

        public int BuildWallKey { get; set; } = (int)Keys.None;
        public int BuildRampKey { get; set; } = (int)Keys.None;
        public int BuildConeKey { get; set; } = (int)Keys.None;
        public int BuildFloorKey { get; set; } = (int)Keys.None;

        public int BuildWalkKey { get; set; } = (int)Keys.None;
        public bool ResetScrollEnabled { get; set; }
        public int ResetScrollKey { get; set; } = (int)Keys.None;
        public int ResetScrollDirection { get; set; } = 0;
    }

    public class PopupState
    {
        public string Id { get; set; } = "";
        public int X { get; set; }
        public int Y { get; set; }
    }

    internal sealed class LanguagePicker : Form
    {
        public string SelectedLanguage { get; private set; } = "en";

        public LanguagePicker()
        {
            Text = "BEH macro";
            FormBorderStyle = FormBorderStyle.FixedDialog;
            StartPosition = FormStartPosition.CenterScreen;
            ClientSize = new Size(360, 142);
            MaximizeBox = false;
            MinimizeBox = false;
            ShowInTaskbar = false;
            TopMost = true;
            BackColor = Color.FromArgb(24, 28, 38);
            ForeColor = Color.White;

            Controls.Add(new Label
            {
                Text = "Choose your language / Escolha seu idioma",
                AutoSize = false,
                TextAlign = ContentAlignment.MiddleCenter,
                Font = new Font("Segoe UI", 10F, FontStyle.Bold),
                Bounds = new Rectangle(12, 20, 336, 34),
                ForeColor = Color.White
            });
            Button english = new Button { Text = "English", Bounds = new Rectangle(42, 78, 124, 38), DialogResult = DialogResult.OK };
            Button portuguese = new Button { Text = "Português", Bounds = new Rectangle(194, 78, 124, 38), DialogResult = DialogResult.OK };
            english.Click += (s, e) => SelectedLanguage = "en";
            portuguese.Click += (s, e) => SelectedLanguage = "pt";
            Controls.Add(english);
            Controls.Add(portuguese);
            AcceptButton = english;
        }
    }
    internal interface ISurface
    {
        void PaintSurface(Graphics g);
    }

    internal static class WindowFx
    {
        public const int Slide = 18;
        public const double DurationMs = 170d;

        public static double EaseOutCubic(double t)
        {
            double inv = 1d - Math.Clamp(t, 0d, 1d);
            return 1d - inv * inv * inv;
        }
    }

    internal static class Ui
    {
        public static readonly Color Key = Color.FromArgb(254, 254, 254);

        public static Color Fg = Color.FromArgb(31, 41, 55);
        public static Color Muted = Color.FromArgb(107, 114, 128);
        public static Color Dim = Color.FromArgb(156, 163, 175);
        public static Color Accent = Color.FromArgb(37, 117, 232);
        public static Color Accent2 = Color.FromArgb(76, 150, 247);
        public static Color Accent3 = Color.FromArgb(29, 90, 200);
        public static Color Tint = Color.FromArgb(232, 241, 253);
        public static Color RowBg = Color.FromArgb(246, 247, 249);
        public static Color RowHover = Color.FromArgb(240, 244, 250);
        public static Color Stroke = Color.FromArgb(229, 231, 235);
        public static Color StrokeStrong = Color.FromArgb(209, 213, 219);
        public static Color Card = Color.White;
        public static Color ChipBg = Color.FromArgb(240, 242, 245);
        public static Color ChipHover = Color.FromArgb(226, 236, 252);
        public static Color ToggleOff = Color.FromArgb(209, 213, 219);
        public static Color BtnHover = Color.FromArgb(226, 239, 254);
        public static Color TintHover = Color.FromArgb(220, 234, 252);
        public static Color TrackBg = Color.FromArgb(229, 231, 235);

        public static bool Dark;
        public static bool Glass;
        private static Color GlassTop;
        private static Color GlassBottom;
        private static int themeMode;

        public static void SetTheme(int mode)
        {
            themeMode = Math.Max(0, Math.Min(3, mode));
            Dark = themeMode == 1 || themeMode == 3;
            Glass = themeMode >= 2;

            if (themeMode == 3)
            {
                Fg = Color.FromArgb(242, 242, 242);
                Muted = Color.FromArgb(168, 168, 168);
                Dim = Color.FromArgb(118, 118, 118);
                Accent = Color.FromArgb(205, 205, 205);
                Accent2 = Color.FromArgb(235, 235, 235);
                Accent3 = Color.FromArgb(160, 160, 160);
                Tint = Color.FromArgb(44, 44, 44);
                TintHover = Color.FromArgb(60, 60, 60);
                Card = Color.FromArgb(7, 7, 7);
                GlassTop = Color.FromArgb(34, 34, 34);
                GlassBottom = Color.FromArgb(3, 3, 3);
                RowBg = Color.FromArgb(17, 17, 17);
                RowHover = Color.FromArgb(29, 29, 29);
                Stroke = Color.FromArgb(55, 55, 55);
                StrokeStrong = Color.FromArgb(83, 83, 83);
                ChipBg = Color.FromArgb(22, 22, 22);
                ChipHover = Color.FromArgb(39, 39, 39);
                ToggleOff = Color.FromArgb(72, 72, 72);
                BtnHover = Color.FromArgb(37, 37, 37);
                TrackBg = Color.FromArgb(28, 28, 28);
            }
            else if (themeMode == 2)
            {
                Fg = Color.FromArgb(29, 48, 72);
                Muted = Color.FromArgb(91, 119, 151);
                Dim = Color.FromArgb(139, 164, 194);
                Accent = Color.FromArgb(54, 130, 231);
                Accent2 = Color.FromArgb(111, 177, 250);
                Accent3 = Color.FromArgb(41, 104, 195);
                Tint = Color.FromArgb(212, 234, 255);
                TintHover = Color.FromArgb(195, 224, 252);
                Card = Color.FromArgb(226, 241, 255);
                GlassTop = Color.FromArgb(255, 255, 255);
                GlassBottom = Color.FromArgb(213, 234, 255);
                RowBg = Color.FromArgb(224, 239, 254);
                RowHover = Color.FromArgb(204, 228, 251);
                Stroke = Color.FromArgb(171, 205, 239);
                StrokeStrong = Color.FromArgb(135, 177, 222);
                ChipBg = Color.FromArgb(208, 229, 251);
                ChipHover = Color.FromArgb(187, 216, 247);
                ToggleOff = Color.FromArgb(174, 199, 226);
                BtnHover = Color.FromArgb(197, 224, 251);
                TrackBg = Color.FromArgb(205, 225, 247);
            }
            else if (themeMode == 1)
            {
                Fg = Color.FromArgb(245, 245, 245);
                Muted = Color.FromArgb(168, 168, 168);
                Dim = Color.FromArgb(120, 120, 120);
                Accent = Color.FromArgb(210, 210, 210);
                Accent2 = Color.FromArgb(235, 235, 235);
                Accent3 = Color.FromArgb(170, 170, 170);
                Tint = Color.FromArgb(36, 36, 36);
                TintHover = Color.FromArgb(52, 52, 52);
                Card = Color.Black;
                GlassTop = Color.FromArgb(20, 20, 20);
                GlassBottom = Color.Black;
                RowBg = Color.FromArgb(13, 13, 13);
                RowHover = Color.FromArgb(25, 25, 25);
                Stroke = Color.FromArgb(48, 48, 48);
                StrokeStrong = Color.FromArgb(78, 78, 78);
                ChipBg = Color.FromArgb(20, 20, 20);
                ChipHover = Color.FromArgb(35, 35, 35);
                ToggleOff = Color.FromArgb(68, 68, 68);
                BtnHover = Color.FromArgb(34, 34, 34);
                TrackBg = Color.FromArgb(26, 26, 26);
            }
            else
            {
                Fg = Color.FromArgb(38, 45, 56);
                Muted = Color.FromArgb(111, 119, 132);
                Dim = Color.FromArgb(157, 164, 175);
                Accent = Color.FromArgb(83, 112, 153);
                Accent2 = Color.FromArgb(126, 151, 185);
                Accent3 = Color.FromArgb(61, 86, 123);
                Tint = Color.FromArgb(235, 239, 245);
                TintHover = Color.FromArgb(223, 230, 240);
                Card = Color.FromArgb(250, 251, 253);
                GlassTop = Card;
                GlassBottom = Card;
                RowBg = Color.FromArgb(244, 246, 249);
                RowHover = Color.FromArgb(236, 240, 246);
                Stroke = Color.FromArgb(222, 227, 235);
                StrokeStrong = Color.FromArgb(198, 207, 219);
                ChipBg = Color.FromArgb(238, 241, 245);
                ChipHover = Color.FromArgb(222, 230, 240);
                ToggleOff = Color.FromArgb(203, 210, 220);
                BtnHover = Color.FromArgb(225, 232, 242);
                TrackBg = Color.FromArgb(226, 230, 237);
            }
        }

        public static void FillGlass(Graphics g, GraphicsPath path)
        {
            if (!Glass)
            {
                using (SolidBrush solid = new SolidBrush(Card))
                    g.FillPath(solid, path);
                return;
            }

            RectangleF bounds = path.GetBounds();
            using (Pen shadow = new Pen(Color.FromArgb(Dark ? 50 : 20, 17, 37, 67), 3f))
                g.DrawPath(shadow, path);
            using (LinearGradientBrush glass = new LinearGradientBrush(bounds, GlassTop, GlassBottom, LinearGradientMode.Vertical))
                g.FillPath(glass, path);

            GraphicsState state = g.Save();
            g.SetClip(path);
            RectangleF shineBounds = new RectangleF(bounds.X, bounds.Y, bounds.Width, Math.Max(14f, bounds.Height * 0.42f));
            using (LinearGradientBrush shine = new LinearGradientBrush(
                shineBounds,
                Color.FromArgb(Dark ? 46 : 125, 255, 255, 255),
                Color.FromArgb(0, 255, 255, 255),
                LinearGradientMode.Vertical))
                g.FillRectangle(shine, shineBounds);
            PointF[] reflectionPoints =
            {
                new PointF(bounds.X + bounds.Width * 0.58f, bounds.Y),
                new PointF(bounds.X + bounds.Width * 0.72f, bounds.Y),
                new PointF(bounds.X + bounds.Width * 0.52f, bounds.Bottom),
                new PointF(bounds.X + bounds.Width * 0.40f, bounds.Bottom)
            };
            using (GraphicsPath reflection = new GraphicsPath())
            using (SolidBrush sheen = new SolidBrush(Color.FromArgb(Dark ? 7 : 13, 255, 255, 255)))
            {
                reflection.AddPolygon(reflectionPoints);
                g.FillPath(sheen, reflection);
            }
            using (Pen innerEdge = new Pen(Color.FromArgb(Dark ? 75 : 190, 255, 255, 255), 1f))
                g.DrawLine(innerEdge, bounds.X + 12, bounds.Y + 1, bounds.Right - 12, bounds.Y + 1);
            g.Restore(state);
        }

        public static readonly Font FTitle = new Font("Segoe UI Semibold", 9.5F);
        public static readonly Font FRow = new Font("Segoe UI Semibold", 8.5F);
        public static readonly Font FSub = new Font("Segoe UI", 8.5F);
        public static readonly Font FBtn = new Font("Segoe UI Semibold", 8.5F);
        public static readonly Font FKey = new Font("Segoe UI Semibold", 9F);
        public static readonly Font FGlyph = new Font("Segoe UI Symbol", 10.5F);
        public static readonly Font FNav = new Font("Segoe UI Semibold", 9F);
        public static readonly Font FSection = new Font("Segoe UI Semibold", 7.5F);
        public static readonly Font FField = new Font("Segoe UI Semibold", 11F);
        public static readonly Font FTiny = new Font("Segoe UI Semibold", 6.5F);
        public static readonly Font FLogo = new Font("Segoe UI Black", 14F, FontStyle.Bold);
        public static readonly Font FBrand = new Font("Segoe UI Black", 12F, FontStyle.Bold);

        public static Point MousePt;
        public static bool FormActive;

        private static readonly List<AnimControl> list = new List<AnimControl>();
        private static System.Windows.Forms.Timer? timer;

        public static void Register(AnimControl c)
        {
            list.Add(c);

            if (timer == null)
            {
                System.Windows.Forms.Timer t = new System.Windows.Forms.Timer { Interval = 16 };
                timer = t;

                t.Tick += (s, e) =>
                {
                    FormActive = Form.ActiveForm != null;

                    int want = FormActive ? 16 : 250;
                    if (t.Interval != want)
                        t.Interval = want;

                    MousePt = Control.MousePosition;

                    for (int i = 0; i < list.Count; i++)
                        list[i].Tick();
                };

                t.Start();
            }
        }

        public static void Unregister(AnimControl c)
        {
            list.Remove(c);
        }

        public static Color Lerp(Color a, Color b, float t)
        {
            if (t < 0f) t = 0f;
            if (t > 1f) t = 1f;

            return Color.FromArgb(
                (int)(a.A + (b.A - a.A) * t),
                (int)(a.R + (b.R - a.R) * t),
                (int)(a.G + (b.G - a.G) * t),
                (int)(a.B + (b.B - a.B) * t));
        }

        public static GraphicsPath Round(RectangleF r, float rad)
        {
            float d = Math.Min(rad * 2f, Math.Min(r.Width, r.Height));
            GraphicsPath p = new GraphicsPath();
            p.AddArc(r.X, r.Y, d, d, 180, 90);
            p.AddArc(r.Right - d, r.Y, d, d, 270, 90);
            p.AddArc(r.Right - d, r.Bottom - d, d, d, 0, 90);
            p.AddArc(r.X, r.Bottom - d, d, d, 90, 90);
            p.CloseFigure();
            return p;
        }

        public static RectangleF Box(Control c)
        {
            return new RectangleF(0.5f, 0.5f, c.Width - 1, c.Height - 1);
        }
        public static void PaintUnder(Control c, Graphics g)
        {
            ISurface? p = c.Parent as ISurface;

            if (p != null)
            {
                GraphicsState st = g.Save();
                g.TranslateTransform(-c.Left, -c.Top);
                p.PaintSurface(g);
                g.Restore(st);
            }
            else
            {
                g.Clear(Key);
            }
        }

        public const TextFormatFlags Center =
            TextFormatFlags.HorizontalCenter |
            TextFormatFlags.VerticalCenter |
            TextFormatFlags.NoPadding |
            TextFormatFlags.NoPrefix |
            TextFormatFlags.EndEllipsis |
            TextFormatFlags.SingleLine;

        public const TextFormatFlags Left =
            TextFormatFlags.Left |
            TextFormatFlags.VerticalCenter |
            TextFormatFlags.NoPadding |
            TextFormatFlags.NoPrefix |
            TextFormatFlags.EndEllipsis |
            TextFormatFlags.SingleLine;
    }

    internal abstract class OwnerControl : Control
    {
        protected OwnerControl()
        {
            SetStyle(
                ControlStyles.UserPaint |
                ControlStyles.AllPaintingInWmPaint |
                ControlStyles.OptimizedDoubleBuffer |
                ControlStyles.ResizeRedraw |
                ControlStyles.Opaque,
                true);

            SetStyle(ControlStyles.Selectable, false);
            TabStop = false;
        }

        protected override void OnPaintBackground(PaintEventArgs e)
        {
        }

        protected override void OnTextChanged(EventArgs e)
        {
            base.OnTextChanged(e);
            Invalidate();
        }

        protected override void OnForeColorChanged(EventArgs e)
        {
            base.OnForeColorChanged(e);
            Invalidate();
        }
    }

    internal abstract class AnimControl : OwnerControl
    {
        protected float Hover;
        protected Point Mouse;

        private bool moved;

        protected AnimControl()
        {
            Ui.Register(this);
        }

        protected override void Dispose(bool disposing)
        {
            if (disposing)
                Ui.Unregister(this);

            base.Dispose(disposing);
        }

        protected virtual bool TracksMouse { get { return false; } }
        protected virtual bool InvalidateChildren { get { return false; } }
        protected virtual bool OnStep() { return false; }

        internal void Tick()
        {
            if (!IsHandleCreated || !Visible)
                return;

            bool inside = false;

            if (Ui.FormActive)
            {
                Point p = PointToClient(Ui.MousePt);
                inside = ClientRectangle.Contains(p);

                if (inside && p != Mouse)
                {
                    Mouse = p;
                    moved = true;
                }
            }

            float t = inside ? 1f : 0f;
            float nh = Hover + (t - Hover) * 0.28f;

            if (Math.Abs(t - nh) < 0.02f)
                nh = t;

            bool changed = nh != Hover || (moved && TracksMouse && inside);

            moved = false;
            Hover = nh;

            if (OnStep())
                changed = true;

            if (changed)
                Invalidate(InvalidateChildren);
        }
    }
    internal sealed class PanelCard : Form, ISurface
    {
        public const int HeaderH = 42;

        public string Title = string.Empty;
        public string Glyph = string.Empty;
        public event Action? Raised;
        public event Action? LayoutChanged;
        public event Action? CloseRequested;

        private int fullHeight;
        private bool collapsed;

        private bool pressed;
        private bool dragging;
        private int pressHit;
        private Point pressScreen;
        private Point startLoc;
        private int hot;
        private readonly System.Windows.Forms.Timer collapseTimer;
        private int collapseStartHeight;
        private int collapseTargetHeight;
        private long collapseStarted;
        private readonly System.Windows.Forms.Timer visibilityTimer;
        private long visibilityStarted;
        private double visibilityFrom;
        private bool visibilityHiding;
        private Point visibilityHome;

        public PanelCard()
        {
            AutoScaleMode = AutoScaleMode.None;
            FormBorderStyle = FormBorderStyle.None;
            ShowInTaskbar = false;
            StartPosition = FormStartPosition.Manual;
            BackColor = Ui.Key;
            TransparencyKey = Ui.Key;
            DoubleBuffered = true;
            TopMost = true;
            KeyPreview = true;

            collapseTimer = new System.Windows.Forms.Timer { Interval = 15 };
            collapseTimer.Tick += AnimateCollapse;
            visibilityTimer = new System.Windows.Forms.Timer { Interval = 15 };
            visibilityTimer.Tick += AnimateVisibility;
        }

        public bool Collapsed { get { return collapsed; } }
        public bool IsHiding { get { return visibilityHiding && visibilityTimer.Enabled; } }
        public Point StableLocation { get { return visibilityTimer.Enabled ? visibilityHome : Location; } }

        public void SetStableLocation(Point location)
        {
            if (visibilityTimer.Enabled)
                visibilityTimer.Stop();
            visibilityHome = location;
            Location = location;
            if (Visible)
                Opacity = 1;
        }

        public void SetFullHeight(int h)
        {
            fullHeight = h;

            if (!collapsed)
                Height = h;
        }

        public void SetCollapsed(bool value)
        {
            if (collapseTimer.Enabled)
                collapseTimer.Stop();

            if (collapsed == value)
                return;

            collapsed = value;
            Height = value ? HeaderH + 4 : fullHeight;

            foreach (Control c in Controls)
                c.Visible = !value;

            Invalidate(true);
        }

        public void SetCollapsedAnimated(bool value)
        {
            if (collapsed == value)
                return;

            if (collapseTimer.Enabled)
                collapseTimer.Stop();

            collapsed = value;
            collapseStartHeight = Height;
            collapseTargetHeight = value ? HeaderH + 4 : fullHeight;
            collapseStarted = Environment.TickCount64;
            if (!value)
                foreach (Control c in Controls)
                    c.Visible = true;

            collapseTimer.Start();
        }

        private void AnimateCollapse(object? sender, EventArgs e)
        {
            double t = Math.Clamp((Environment.TickCount64 - collapseStarted) / WindowFx.DurationMs, 0d, 1d);
            double eased = WindowFx.EaseOutCubic(t);
            Height = collapseStartHeight + (int)Math.Round((collapseTargetHeight - collapseStartHeight) * eased);

            if (t < 1d)
                return;

            collapseTimer.Stop();
            Height = collapseTargetHeight;
            if (collapsed)
                foreach (Control c in Controls)
                    c.Visible = false;
            Invalidate(true);
        }

        public void AnimateShow(IWin32Window owner)
        {
            if (visibilityTimer.Enabled)
                visibilityTimer.Stop();
            if (!Visible)
            {
                visibilityHome = Location;
                Opacity = 0;
                Location = new Point(visibilityHome.X, visibilityHome.Y + WindowFx.Slide);
                Show(owner);
            }
            visibilityFrom = Opacity;
            visibilityHiding = false;
            visibilityStarted = Environment.TickCount64;
            visibilityTimer.Start();
        }

        public void AnimateHide()
        {
            if (!Visible)
                return;
            if (visibilityTimer.Enabled)
                visibilityTimer.Stop();
            else
                visibilityHome = Location;
            visibilityFrom = Opacity;
            visibilityHiding = true;
            visibilityStarted = Environment.TickCount64;
            visibilityTimer.Start();
        }

        public void MoveBy(Point delta)
        {
            if (delta.IsEmpty)
                return;

            Location = new Point(Left + delta.X, Top + delta.Y);
            if (visibilityTimer.Enabled)
                visibilityHome = new Point(visibilityHome.X + delta.X, visibilityHome.Y + delta.Y);
        }

        private void AnimateVisibility(object? sender, EventArgs e)
        {
            double t = Math.Clamp((Environment.TickCount64 - visibilityStarted) / WindowFx.DurationMs, 0d, 1d);
            double eased = WindowFx.EaseOutCubic(t);
            Opacity = visibilityHiding
                ? visibilityFrom * (1d - eased)
                : visibilityFrom * (1d - eased) + eased;
            int offset = (int)Math.Round(WindowFx.Slide * (visibilityHiding ? eased : 1d - eased));
            Location = new Point(visibilityHome.X, visibilityHome.Y + offset);
            if (t < 1d)
                return;

            visibilityTimer.Stop();
            Location = visibilityHome;
            if (visibilityHiding)
            {
                Hide();
                Opacity = 1d;
            }
            else
            {
                Opacity = 1d;
            }
        }

        private int HitTest(Point p)
        {
            if (p.Y < 0 || p.Y >= HeaderH) return -1;
            if (p.X >= Width - 32) return 2;
            if (p.X >= Width - 60) return 1;
            return 0;
        }

        protected override void OnMouseDown(MouseEventArgs e)
        {
            base.OnMouseDown(e);

            if (e.Button != MouseButtons.Left)
                return;

            int hit = HitTest(e.Location);

            if (hit < 0)
                return;

            pressed = true;
            dragging = false;
            pressHit = hit;
            pressScreen = Control.MousePosition;
            startLoc = Location;

            Action? r = Raised;
            if (r != null) r();
        }

        protected override void OnMouseMove(MouseEventArgs e)
        {
            base.OnMouseMove(e);

            if (pressed && pressHit != 2)
            {
                Point cur = Control.MousePosition;
                int dx = cur.X - pressScreen.X;
                int dy = cur.Y - pressScreen.Y;

                if (!dragging && pressHit == 0 && (Math.Abs(dx) > 3 || Math.Abs(dy) > 3))
                    dragging = true;

                if (dragging)
                {
                    Rectangle desktop = SystemInformation.VirtualScreen;
                    int nx = Math.Max(desktop.Left, Math.Min(desktop.Right - Width, startLoc.X + dx));
                    int ny = Math.Max(desktop.Top, Math.Min(desktop.Bottom - HeaderH - 4, startLoc.Y + dy));

                    if (Left != nx || Top != ny)
                        Location = new Point(nx, ny);
                }

                return;
            }

            int h = HitTest(e.Location);
            int nh = h == 1 ? 1 : (h == 2 ? 2 : 0);

            if (nh != hot)
            {
                hot = nh;
                Invalidate();
            }

            Cursor = h == 0 ? Cursors.SizeAll : (h > 0 ? Cursors.Hand : Cursors.Default);
        }

        protected override void OnMouseLeave(EventArgs e)
        {
            base.OnMouseLeave(e);

            if (hot != 0)
            {
                hot = 0;
                Invalidate();
            }
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            base.OnMouseUp(e);

            if (e.Button != MouseButtons.Left || !pressed)
                return;

            bool wasDrag = dragging;

            pressed = false;
            dragging = false;

            if (wasDrag)
            {
                Action? m = LayoutChanged;
                if (m != null) m();
                return;
            }

            int hit = HitTest(e.Location);

            if (pressHit == 2)
            {
                if (hit == 2)
                {
                    Action? c = CloseRequested;
                    if (c != null) c();
                }
            }
            else
            {
                SetCollapsedAnimated(!collapsed);

                Action? m2 = LayoutChanged;
                if (m2 != null) m2();
            }
        }

        public void PaintSurface(Graphics g)
        {
            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            using (GraphicsPath p = Ui.Round(Ui.Box(this), 10))
            {
                Ui.FillGlass(g, p);

                using (Pen pen = new Pen(Ui.Stroke, 1f))
                    g.DrawPath(pen, p);
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            PaintSurface(g);

            TextRenderer.DrawText(g, Glyph, Ui.FGlyph,
                new Rectangle(10, 0, 26, HeaderH), Ui.Accent, Ui.Center);

            TextRenderer.DrawText(g, Title, Ui.FTitle,
                new Rectangle(40, 0, Width - 100, HeaderH), Ui.Fg, Ui.Left);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            float cy = HeaderH / 2f;
            float ax = Width - 44;
            float s = collapsed ? -1f : 1f;

            using (Pen pen = new Pen(hot == 1 ? Ui.Accent : Ui.Dim, 1.6f))
            {
                pen.StartCap = LineCap.Round;
                pen.EndCap = LineCap.Round;
                pen.LineJoin = LineJoin.Round;

                g.DrawLines(pen, new[]
                {
                    new PointF(ax - 4, cy + 2 * s),
                    new PointF(ax, cy - 2 * s),
                    new PointF(ax + 4, cy + 2 * s)
                });
            }
            float xx = Width - 18;

            using (Pen pen = new Pen(hot == 2 ? Color.FromArgb(220, 38, 38) : Ui.Dim, 1.6f))
            {
                pen.StartCap = LineCap.Round;
                pen.EndCap = LineCap.Round;

                g.DrawLine(pen, xx - 4, cy - 4, xx + 4, cy + 4);
                g.DrawLine(pen, xx - 4, cy + 4, xx + 4, cy - 4);
            }
        }
    }
    internal sealed class FeatureRow : AnimControl, ISurface
    {
        public string Title = string.Empty;
        public int TextWidth = 90;

        public bool IsInfoHit(Point point)
        {
            Size ts = TextRenderer.MeasureText(Title, Ui.FRow, new Size(300, 20), TextFormatFlags.NoPadding);
            int tw = Math.Min(ts.Width, TextWidth - 24);
            int hx = 10 + tw + 6;
            return new Rectangle(hx - 3, (Height - 18) / 2, 18, 18).Contains(point);
        }

        protected override bool InvalidateChildren { get { return true; } }

        public void PaintSurface(Graphics g)
        {
            Ui.PaintUnder(this, g);

            if (Hover > 0.01f)
            {
                g.SmoothingMode = SmoothingMode.AntiAlias;

                using (GraphicsPath p = Ui.Round(Ui.Box(this), 8))
                using (SolidBrush b = new SolidBrush(Color.FromArgb((int)(255 * Hover), Ui.RowHover)))
                    g.FillPath(b, p);
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            PaintSurface(g);

            Size ts = TextRenderer.MeasureText(Title, Ui.FRow, new Size(300, 20), TextFormatFlags.NoPadding);
            int tw = Math.Min(ts.Width, TextWidth - 24);

            TextRenderer.DrawText(g, Title, Ui.FRow,
                new Rectangle(10, 0, tw + 2, Height), Ui.Fg, Ui.Left);

            int hx = 10 + tw + 6;
            int d = 12;
            float cy = Height / 2f;

            g.SmoothingMode = SmoothingMode.AntiAlias;

            using (Pen pen = new Pen(Ui.Dim, 1f))
                g.DrawEllipse(pen, hx, cy - d / 2f, d, d);

            TextRenderer.DrawText(g, "?", Ui.FTiny,
                new Rectangle(hx, (int)(cy - d / 2f), d + 1, d), Ui.Dim, Ui.Center);
        }
    }

    internal sealed class DotsButton : AnimControl
    {
        public DotsButton()
        {
            Cursor = Cursors.Hand;
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            if (Hover > 0.01f)
            {
                using (GraphicsPath p = Ui.Round(Ui.Box(this), 6))
                using (SolidBrush b = new SolidBrush(Color.FromArgb((int)(255 * Hover), Ui.Tint)))
                    g.FillPath(b, p);
            }

            float cx = Width / 2f;
            float cy = Height / 2f;

            using (SolidBrush b = new SolidBrush(Ui.Lerp(Ui.Dim, Ui.Accent, Hover)))
            {
                for (int i = -1; i <= 1; i++)
                    g.FillEllipse(b, cx - 1.6f, cy + i * 5f - 1.6f, 3.2f, 3.2f);
            }
        }
    }
    internal sealed class RowCard : OwnerControl, ISurface
    {
        public string Title = string.Empty;
        public string Subtitle = string.Empty;
        public int TextWidth;

        public void PaintSurface(Graphics g)
        {
            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            using (GraphicsPath path = Ui.Round(Ui.Box(this), 9))
            {
                using (SolidBrush b = new SolidBrush(Ui.RowBg))
                    g.FillPath(b, path);

                using (Pen pen = new Pen(Ui.Stroke, 1f))
                    g.DrawPath(pen, path);
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            PaintSurface(g);

            int tw = TextWidth > 0 ? TextWidth : Math.Max(100, Width - 28);

            if (string.IsNullOrEmpty(Subtitle))
            {
                TextRenderer.DrawText(g, Title, Ui.FTitle,
                    new Rectangle(14, 0, tw, Height), Ui.Fg, Ui.Left);
            }
            else
            {
                int lt = 20;
                int ls = 16;
                int top = (Height - (lt + ls)) / 2;

                TextRenderer.DrawText(g, Title, Ui.FTitle,
                    new Rectangle(14, top, tw, lt), Ui.Fg, Ui.Left);

                TextRenderer.DrawText(g, Subtitle, Ui.FSub,
                    new Rectangle(14, top + lt, tw, ls), Ui.Muted, Ui.Left);
            }
        }
    }
    internal sealed class TabBar : AnimControl
    {
        public string[] Items = new string[0];
        public event Action<int>? Changed;

        private int selected;
        private float pos;

        public TabBar()
        {
            Cursor = Cursors.Hand;
        }

        public int Selected
        {
            get { return selected; }
            set
            {
                selected = value;
                pos = value;
                Invalidate();
            }
        }

        protected override bool OnStep()
        {
            if (pos == selected)
                return false;

            pos += (selected - pos) * 0.3f;

            if (Math.Abs(selected - pos) < 0.01f)
                pos = selected;

            return true;
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            base.OnMouseUp(e);

            if (e.Button != MouseButtons.Left || !ClientRectangle.Contains(e.Location) || Items.Length == 0)
                return;

            int idx = Math.Max(0, Math.Min(Items.Length - 1, e.X * Items.Length / Math.Max(1, Width)));

            if (idx != selected)
            {
                selected = idx;
                Invalidate();

                Action<int>? h = Changed;
                if (h != null) h(idx);
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            if (Items.Length == 0)
                return;

            using (GraphicsPath p = Ui.Round(Ui.Box(this), 9))
            using (SolidBrush b = new SolidBrush(Ui.TrackBg))
                g.FillPath(b, p);

            float inner = 3f;
            float tw = (Width - 2 * inner) / Items.Length;

            RectangleF t = new RectangleF(inner + pos * tw, inner, tw, Height - 2 * inner);

            using (GraphicsPath tp = Ui.Round(t, 7))
            using (SolidBrush tb = new SolidBrush(Ui.Accent))
                g.FillPath(tb, tp);

            for (int i = 0; i < Items.Length; i++)
            {
                Rectangle cell = new Rectangle((int)(inner + i * tw), 0, (int)tw, Height);
                float near = Math.Min(1f, Math.Abs(pos - i));

                TextRenderer.DrawText(g, Items[i], Ui.FBtn, cell,
                    Ui.Lerp(Color.White, Ui.Muted, near), Ui.Center);
            }
        }
    }
    internal sealed class BindTile : AnimControl
    {
        public string Title = string.Empty;
        public bool HasSecondary;
        public string PrimaryLabel = "Key";
        public string SecondaryLabel = "Toggle";

        public event Action? Change;
        public event Action? Clear;
        public event Action? SecondaryChange;
        public event Action? SecondaryClear;

        private string keyText = "?";
        private string secondaryKeyText = "?";

        public string KeyText
        {
            get { return keyText; }
            set
            {
                if (keyText == value) return;
                keyText = value;
                Invalidate();
            }
        }

        public string SecondaryKeyText
        {
            get { return secondaryKeyText; }
            set
            {
                if (secondaryKeyText == value) return;
                secondaryKeyText = value;
                Invalidate();
            }
        }

        public BindTile()
        {
            Cursor = Cursors.Hand;
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            base.OnMouseUp(e);

            if (!ClientRectangle.Contains(e.Location))
                return;

            if (HasSecondary && e.X >= SecondaryChipLeft())
            {
                if (e.Button == MouseButtons.Left)
                    SecondaryChange?.Invoke();
                else if (e.Button == MouseButtons.Right)
                    SecondaryClear?.Invoke();
            }
            else if (e.Button == MouseButtons.Left)
            {
                Action? h = Change;
                if (h != null) h();
            }
            else if (e.Button == MouseButtons.Right)
            {
                Action? h = Clear;
                if (h != null) h();
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            using (GraphicsPath p = Ui.Round(Ui.Box(this), 8))
            {
                using (SolidBrush b = new SolidBrush(Ui.Lerp(Ui.RowBg, Ui.RowHover, Hover)))
                    g.FillPath(b, p);

                using (Pen pen = new Pen(Ui.Lerp(Ui.Stroke, Ui.Accent2, Hover), 1f))
                    g.DrawPath(pen, p);
            }

            if (HasSecondary)
            {
                int cw = 54;
                int gap = 5;
                int primaryLeft = Width - 10 - cw * 2 - gap;
                int secondaryLeft = primaryLeft + cw + gap;
                Rectangle primaryChip = new Rectangle(primaryLeft, Height - 25, cw, 20);
                Rectangle secondaryChip = new Rectangle(secondaryLeft, Height - 25, cw, 20);

                DrawDualChip(g, primaryChip, PrimaryLabel, keyText);
                DrawDualChip(g, secondaryChip, SecondaryLabel, secondaryKeyText);

                TextRenderer.DrawText(g, Title, Ui.FRow,
                    new Rectangle(12, 0, primaryLeft - 18, Height), Ui.Fg, Ui.Left);
                return;
            }

            Size ks = TextRenderer.MeasureText(keyText, Ui.FRow, new Size(200, 20), TextFormatFlags.NoPadding);
            int cwSingle = Math.Max(30, Math.Min(110, ks.Width + 18));
            Rectangle chip = new Rectangle(Width - 10 - cwSingle, (Height - 22) / 2, cwSingle, 22);

            using (GraphicsPath cp = Ui.Round(chip, 6))
            using (SolidBrush cb = new SolidBrush(Ui.Lerp(Ui.ChipBg, Ui.ChipHover, Hover)))
                g.FillPath(cb, cp);

            TextRenderer.DrawText(g, Title, Ui.FRow,
                new Rectangle(12, 0, Width - cwSingle - 34, Height), Ui.Fg, Ui.Left);

            TextRenderer.DrawText(g, keyText, Ui.FRow, chip,
                keyText == "?" ? Ui.Dim : Ui.Fg, Ui.Center);
        }

        private int SecondaryChipLeft()
        {
            return Width - 10 - 54;
        }

        private static void DrawDualChip(Graphics g, Rectangle chip, string label, string text)
        {
            TextRenderer.DrawText(g, label, Ui.FTiny,
                new Rectangle(chip.Left, 0, chip.Width, 13), Ui.Muted, Ui.Center);
            using (GraphicsPath cp = Ui.Round(chip, 5))
            using (SolidBrush cb = new SolidBrush(Ui.ChipBg))
                g.FillPath(cb, cp);
            TextRenderer.DrawText(g, text, Ui.FTiny, chip,
                text == "?" ? Ui.Dim : Ui.Fg, Ui.Center);
        }
    }
    internal sealed class CheckRow : AnimControl
    {
        public string Title = string.Empty;
        public string Sub = string.Empty;

        public bool IsOn { get { return on; } }

        public event Action<bool>? Toggled;

        private bool on;

        public CheckRow()
        {
            Cursor = Cursors.Hand;
        }

        public void SetOn(bool value)
        {
            if (on == value) return;
            on = value;
            Invalidate();
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            base.OnMouseUp(e);

            if (e.Button != MouseButtons.Left || !ClientRectangle.Contains(e.Location))
                return;

            on = !on;
            Invalidate();

            Action<bool>? h = Toggled;
            if (h != null) h(on);
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            RectangleF box = new RectangleF(2, 4, 16, 16);

            using (GraphicsPath p = Ui.Round(box, 4))
            {
                using (SolidBrush b = new SolidBrush(on ? Ui.Accent : Ui.Card))
                    g.FillPath(b, p);

                using (Pen pen = new Pen(on ? Ui.Accent : Ui.Lerp(Ui.StrokeStrong, Ui.Accent2, Hover), 1.2f))
                    g.DrawPath(pen, p);
            }

            if (on)
            {
                using (Pen cp = new Pen(Color.White, 1.8f))
                {
                    cp.StartCap = LineCap.Round;
                    cp.EndCap = LineCap.Round;
                    cp.LineJoin = LineJoin.Round;

                    g.DrawLines(cp, new[]
                    {
                        new PointF(5.5f, 12f),
                        new PointF(8.5f, 15f),
                        new PointF(14f, 8.5f)
                    });
                }
            }

            TextRenderer.DrawText(g, Title, Ui.FRow,
                new Rectangle(28, 2, Width - 30, 20), Ui.Fg, Ui.Left);

            if (!string.IsNullOrEmpty(Sub))
            {
                TextRenderer.DrawText(g, Sub, Ui.FSub,
                    new Rectangle(28, 22, Width - 30, 18), Ui.Dim, Ui.Left);
            }
        }
    }
    internal sealed class SectionTitle : OwnerControl
    {
        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            using (SolidBrush b = new SolidBrush(Ui.Accent))
                g.FillRectangle(b, 0, 3, 2, Height - 6);

            TextRenderer.DrawText(g, Text, Ui.FSection,
                new Rectangle(8, 0, 300, Height), Ui.Dim, Ui.Left);

            int tw = TextRenderer.MeasureText(Text, Ui.FSection, new Size(300, Height), TextFormatFlags.NoPadding).Width;
            int lx = 8 + tw + 10;

            if (Width - lx > 4)
            {
                using (Pen pen = new Pen(Ui.Stroke, 1f))
                    g.DrawLine(pen, lx, Height / 2, Width, Height / 2);
            }
        }
    }
    internal sealed class PopupCard : Form, ISurface
    {
        public string Title = string.Empty;
        public string Glyph = string.Empty;
        public string Language = "en";
        public bool ShowFooter;
        public bool HasSavedLocation;
        public int NextY = 52;
        public Point StableLocation { get { return animating ? animationHome : Location; } }

        private readonly System.Windows.Forms.Timer animationTimer;
        private Point animationHome;
        private long animationStarted;
        private double animationFrom;
        private double animationTo;
        private bool animationHiding;
        private bool animating;

        [DllImport("user32.dll")]
        private static extern bool ReleaseCapture();

        [DllImport("user32.dll", CharSet = CharSet.Auto)]
        private static extern IntPtr SendMessage(IntPtr hWnd, int message, IntPtr wParam, IntPtr lParam);

        public PopupCard()
        {
            AutoScaleMode = AutoScaleMode.None;
            FormBorderStyle = FormBorderStyle.None;
            ShowInTaskbar = false;
            StartPosition = FormStartPosition.Manual;
            BackColor = Ui.Key;
            TransparencyKey = Ui.Key;
            DoubleBuffered = true;
            TopMost = true;
            KeyPreview = true;

            animationTimer = new System.Windows.Forms.Timer { Interval = 15 };
            animationTimer.Tick += AnimatePopup;
            LocationChanged += (s, e) =>
            {
                if (!animating)
                    animationHome = Location;
            };
        }

        public void AnimateShow(IWin32Window owner)
        {
            if (animationTimer.Enabled)
                animationTimer.Stop();

            if (!Visible)
            {
                animationHome = Location;
                animating = true;
                Opacity = 0;
                Location = new Point(animationHome.X, animationHome.Y + WindowFx.Slide);
                Show(owner);
                ActiveControl = null;
            }
            else if (!animating)
            {
                animationHome = Location;
            }

            BeginAnimation(false, Opacity, 1d);
        }

        public void AnimateHide()
        {
            if (!Visible)
                return;

            BeginAnimation(true, Opacity, 0d);
        }

        public void SetStableLocation(Point location)
        {
            if (animationTimer.Enabled)
                animationTimer.Stop();
            animating = false;
            animationHome = location;
            Location = location;
            if (Visible)
                Opacity = 1;
        }

        private void BeginAnimation(bool hiding, double from, double to)
        {
            animationHiding = hiding;
            animationFrom = Math.Clamp(from, 0d, 1d);
            animationTo = to;
            animationStarted = Environment.TickCount64;
            animating = true;
            animationTimer.Start();
        }

        private void AnimatePopup(object? sender, EventArgs e)
        {
            double t = Math.Clamp((Environment.TickCount64 - animationStarted) / WindowFx.DurationMs, 0d, 1d);
            double eased = WindowFx.EaseOutCubic(t);
            Opacity = animationFrom + (animationTo - animationFrom) * eased;
            int offset = (int)Math.Round(WindowFx.Slide * (animationHiding ? eased : 1d - eased));
            Location = new Point(animationHome.X, animationHome.Y + offset);

            if (t < 1d)
                return;

            animationTimer.Stop();
            animating = false;
            Location = animationHome;
            Opacity = animationTo;
            if (animationHiding)
            {
                Hide();
                Opacity = 0;
            }
        }

        public void PaintSurface(Graphics g)
        {
            Ui.PaintUnder(this, g);
            g.SmoothingMode = SmoothingMode.AntiAlias;
            using (GraphicsPath p = Ui.Round(Ui.Box(this), 12))
            {
                Ui.FillGlass(g, p);
                using (Pen pen = new Pen(Ui.StrokeStrong, 1f))
                    g.DrawPath(pen, p);
            }
            using (Pen sep = new Pen(Ui.Stroke, 1f))
            {
                g.DrawLine(sep, 14, 44, Width - 14, 44);
                if (ShowFooter)
                    g.DrawLine(sep, 20, Height - 38, Width - 20, Height - 38);
            }
        }

        protected override void OnMouseDown(MouseEventArgs e)
        {
            if (e.Button == MouseButtons.Left && e.Y < 44 && e.X < Width - 48)
            {
                ReleaseCapture();
                SendMessage(Handle, 0xA1, new IntPtr(2), IntPtr.Zero);
            }
            base.OnMouseDown(e);
        }

        protected override void OnMouseMove(MouseEventArgs e)
        {
            Cursor = e.Y < 44 && e.X < Width - 48 ? Cursors.SizeAll : Cursors.Default;
            base.OnMouseMove(e);
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;
            PaintSurface(g);
            int tx = 16;
            if (!string.IsNullOrEmpty(Glyph))
            {
                TextRenderer.DrawText(g, Glyph, Ui.FGlyph,
                    new Rectangle(14, 0, 26, 44), Ui.Accent, Ui.Center);
                tx = 44;
            }
            TextRenderer.DrawText(g, Title, Ui.FTitle,
                new Rectangle(tx, 0, Width - 90, 44), Ui.Fg, Ui.Left);
            if (ShowFooter)
            {
                TextRenderer.DrawText(g, Language == "pt" ? "Esc para fechar" : "Esc to close", Ui.FSub,
                    new Rectangle(20, Height - 36, 200, 34), Ui.Dim, Ui.Left);
                TextRenderer.DrawText(g, Language == "pt" ? "por @beh macro" : "by @beh macro", Ui.FSub,
                    new Rectangle(Width - 220, Height - 36, 200, 34), Ui.Accent,
                    TextFormatFlags.Right | TextFormatFlags.VerticalCenter |
                    TextFormatFlags.NoPadding | TextFormatFlags.SingleLine);
            }
        }
    }
    internal sealed class SidebarCard : OwnerControl, ISurface
    {
        private string hint = "";

        public string Hint
        {
            get { return hint; }
            set
            {
                if (hint == value) return;
                hint = value;
                Invalidate();
            }
        }

        public void PaintSurface(Graphics g)
        {
            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            using (GraphicsPath p = Ui.Round(Ui.Box(this), 12))
            {
                Ui.FillGlass(g, p);

                using (Pen pen = new Pen(Ui.Stroke, 1f))
                    g.DrawPath(pen, p);
            }

            using (Pen sep = new Pen(Ui.Stroke, 1f))
            {
                g.DrawLine(sep, 14, Height - 132, Width - 14, Height - 132);
                g.DrawLine(sep, 14, Height - 52, Width - 14, Height - 52);
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            PaintSurface(g);

            RectangleF logo = new RectangleF(14, 14, 38, 38);

            using (GraphicsPath lp = Ui.Round(logo, 11))
            using (LinearGradientBrush lb = new LinearGradientBrush(logo, Ui.Accent, Ui.Accent2, 45f))
                g.FillPath(lb, lp);

            Color logoLetter = Ui.Dark ? Color.FromArgb(12, 12, 12) : Color.White;
            TextRenderer.DrawText(g, "B", Ui.FLogo, Rectangle.Round(logo), logoLetter, Ui.Center);

            TextRenderer.DrawText(g, "BEH", Ui.FBrand, new Rectangle(60, 12, 120, 22), Ui.Fg, Ui.Left);
            TextRenderer.DrawText(g, "M A C R O", Ui.FSection, new Rectangle(61, 34, 120, 14), Ui.Accent, Ui.Left);

            TextRenderer.DrawText(g, "MISC", Ui.FSection, new Rectangle(16, Height - 124, 100, 14), Ui.Dim, Ui.Left);

            TextRenderer.DrawText(g, "☺", Ui.FGlyph, new Rectangle(10, Height - 44, 30, 32), Ui.Muted, Ui.Center);
            TextRenderer.DrawText(g, "☆", Ui.FGlyph, new Rectangle(Width - 72, Height - 44, 30, 32), Ui.Muted, Ui.Center);
            TextRenderer.DrawText(g, "▯", Ui.FGlyph, new Rectangle(Width - 40, Height - 44, 30, 32), Ui.Muted, Ui.Center);

            TextRenderer.DrawText(g, hint, Ui.FSection,
                new Rectangle(44, Height - 46, Width - 120, 16), Ui.Muted, Ui.Center);
            TextRenderer.DrawText(g, "by @beh macro", Ui.FSection,
                new Rectangle(44, Height - 29, Width - 120, 16), Ui.Accent, Ui.Center);
        }
    }

    internal sealed class NavItem : AnimControl
    {
        public string Glyph = string.Empty;
        public bool Tinted;
        public bool Dashed;

        public NavItem()
        {
            Cursor = Cursors.Hand;
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            using (GraphicsPath p = Ui.Round(Ui.Box(this), 8))
            {
                if (Dashed)
                {
                    using (SolidBrush b = new SolidBrush(Color.FromArgb((int)(255 * Hover), Ui.RowHover)))
                        g.FillPath(b, p);

                    using (Pen pen = new Pen(Ui.StrokeStrong, 1f))
                    {
                        pen.DashStyle = DashStyle.Dash;
                        g.DrawPath(pen, p);
                    }
                }
                else if (Tinted)
                {
                    using (SolidBrush b = new SolidBrush(
                        Ui.Lerp(Ui.Tint, Ui.TintHover, Hover)))
                        g.FillPath(b, p);
                }
                else if (Hover > 0.01f)
                {
                    using (SolidBrush b = new SolidBrush(Color.FromArgb((int)(255 * Hover), Ui.RowHover)))
                        g.FillPath(b, p);
                }
            }

            TextRenderer.DrawText(g, Glyph, Ui.FGlyph,
                new Rectangle(8, 0, 28, Height), Tinted ? Ui.Accent : Ui.Muted, Ui.Center);

            Color tc = Tinted ? Ui.Accent3 : (Dashed ? Ui.Muted : Ui.Fg);

            TextRenderer.DrawText(g, Text, Ui.FNav,
                new Rectangle(42, 0, Width - 70, Height), tc, Ui.Left);

            if (!Dashed)
            {
                float cx = Width - 16;
                float cy = Height / 2f;

                using (Pen pen = new Pen(Tinted ? Ui.Accent : Ui.Dim, 1.6f))
                {
                    pen.StartCap = LineCap.Round;
                    pen.EndCap = LineCap.Round;
                    pen.LineJoin = LineJoin.Round;

                    g.DrawLines(pen, new[]
                    {
                        new PointF(cx - 2.5f, cy - 4),
                        new PointF(cx + 2.5f, cy),
                        new PointF(cx - 2.5f, cy + 4)
                    });
                }
            }
        }
    }

    internal enum BtnStyle
    {
        Ghost,
        Icon,
        Minus
    }

    internal sealed class GlassButton : AnimControl
    {
        public BtnStyle Style = BtnStyle.Ghost;

        private bool down;

        public GlassButton()
        {
            Cursor = Cursors.Hand;
        }

        protected override void OnMouseDown(MouseEventArgs e)
        {
            down = true;
            Invalidate();
            base.OnMouseDown(e);
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            down = false;
            Invalidate();
            base.OnMouseUp(e);
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            RectangleF r = Ui.Box(this);

            float h = Math.Min(1f, Hover + (down ? 0.4f : 0f));

            using (GraphicsPath p = Ui.Round(r, 8))
            {
                using (SolidBrush b = new SolidBrush(
                    Ui.Lerp(Ui.Card, Ui.BtnHover, h)))
                    g.FillPath(b, p);

                using (Pen pen = new Pen(Ui.Lerp(Ui.StrokeStrong, Ui.Accent2, Hover), 1f))
                    g.DrawPath(pen, p);
            }

            if (Style == BtnStyle.Icon || Style == BtnStyle.Minus)
            {
                float cx = Width / 2f;
                float cy = Height / 2f;
                float s = 5f;

                Color hc = Style == BtnStyle.Icon ? Color.FromArgb(220, 38, 38) : Ui.Accent;

                using (Pen pen = new Pen(Ui.Lerp(Ui.Muted, hc, Hover), 1.8f))
                {
                    pen.StartCap = LineCap.Round;
                    pen.EndCap = LineCap.Round;

                    if (Style == BtnStyle.Icon)
                    {
                        g.DrawLine(pen, cx - s, cy - s, cx + s, cy + s);
                        g.DrawLine(pen, cx - s, cy + s, cx + s, cy - s);
                    }
                    else
                    {
                        g.DrawLine(pen, cx - s, cy, cx + s, cy);
                    }
                }
            }
            else
            {
                TextRenderer.DrawText(g, Text, Ui.FBtn, ClientRectangle,
                    Ui.Lerp(Ui.Fg, Ui.Accent3, Hover), Ui.Center);
            }
        }
    }
    internal sealed class Segmented : AnimControl
    {
        public event Action<bool>? Toggled;

        private bool on;
        private float pos;

        public Segmented()
        {
            Cursor = Cursors.Hand;
        }

        public void SetOn(bool value)
        {
            on = value;
            Invalidate();
        }

        protected override bool OnStep()
        {
            float t = on ? 1f : 0f;

            if (pos == t)
                return false;

            pos += (t - pos) * 0.3f;

            if (Math.Abs(t - pos) < 0.01f)
                pos = t;

            return true;
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            base.OnMouseUp(e);

            if (e.Button != MouseButtons.Left || !ClientRectangle.Contains(e.Location))
                return;

            on = !on;
            Invalidate();

            Action<bool>? h = Toggled;
            if (h != null) h(on);
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            RectangleF r = Ui.Box(this);

            using (GraphicsPath p = Ui.Round(r, Height / 2f))
            using (SolidBrush b = new SolidBrush(
                Ui.Lerp(Ui.ToggleOff, Ui.Accent, pos)))
            {
                g.FillPath(b, p);
            }

            float d = Height - 6;
            float x = 3 + pos * (Width - 6 - d);

            using (SolidBrush sh = new SolidBrush(Color.FromArgb(40, 0, 0, 0)))
                g.FillEllipse(sh, x, 4f, d, d);

            using (SolidBrush k = new SolidBrush(Ui.Card))
                g.FillEllipse(k, x, 3f, d, d);
        }
    }
    internal sealed class FpsPicker : AnimControl
    {
        public readonly int[] Values = { 60, 120, 144, 165, 240, 360, 500 };
        public event Action<int>? Changed;

        private int selected = 2;
        private float pos = 2f;

        public FpsPicker()
        {
            Cursor = Cursors.Hand;
        }

        public void SetValue(int fps)
        {
            int idx = Array.IndexOf(Values, fps);
            if (idx < 0) idx = 2;

            selected = idx;
            Invalidate();
        }

        protected override bool OnStep()
        {
            if (pos == selected)
                return false;

            pos += (selected - pos) * 0.3f;

            if (Math.Abs(selected - pos) < 0.01f)
                pos = selected;

            return true;
        }

        protected override void OnMouseUp(MouseEventArgs e)
        {
            base.OnMouseUp(e);

            if (e.Button != MouseButtons.Left || !ClientRectangle.Contains(e.Location))
                return;

            int idx = Math.Max(0, Math.Min(Values.Length - 1, e.X * Values.Length / Math.Max(1, Width)));

            if (idx != selected)
            {
                selected = idx;
                Invalidate();

                Action<int>? h = Changed;
                if (h != null) h(Values[idx]);
            }
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            RectangleF r = Ui.Box(this);

            using (GraphicsPath p = Ui.Round(r, 10))
            {
                using (SolidBrush b = new SolidBrush(Ui.TrackBg))
                    g.FillPath(b, p);
            }

            float inner = 3f;
            float tw = (Width - 2 * inner) / Values.Length;

            RectangleF t = new RectangleF(inner + pos * tw, inner, tw, Height - 2 * inner);

            using (GraphicsPath tp = Ui.Round(t, 8))
            using (SolidBrush tb = new SolidBrush(Ui.Accent))
            {
                g.FillPath(tb, tp);
            }

            for (int i = 0; i < Values.Length; i++)
            {
                Rectangle cell = new Rectangle((int)(inner + i * tw), 0, (int)tw, Height);
                float near = Math.Min(1f, Math.Abs(pos - i));

                TextRenderer.DrawText(g, Values[i].ToString(), Ui.FBtn, cell,
                    Ui.Lerp(Color.White, Ui.Muted, near), Ui.Center);
            }
        }
    }

    internal sealed class TextLabel : OwnerControl
    {
        public int Tone;

        protected override void OnPaint(PaintEventArgs e)
        {
            Ui.PaintUnder(this, e.Graphics);

            Color c = Tone == 0 ? Ui.Fg : (Tone == 1 ? Ui.Muted : Ui.Dim);

            TextRenderer.DrawText(e.Graphics, Text, Font, ClientRectangle, c, Ui.Left);
        }
    }

    internal sealed class Field : OwnerControl
    {
        public readonly TextBox Box;
        public string Unit = "ms";
        private bool focused;

        public Field()
        {
            Box = new TextBox
            {
                BorderStyle = BorderStyle.None,
                BackColor = Ui.Card,
                ForeColor = Ui.Fg,
                Font = Ui.FField,
                TextAlign = HorizontalAlignment.Center,
                MaxLength = 4
            };

            Box.Enter += (s, e) => { focused = true; Invalidate(); };
            Box.Leave += (s, e) => { focused = false; Invalidate(); };

            Controls.Add(Box);

            Click += (s, e) => Box.Focus();
        }

        protected override void OnSizeChanged(EventArgs e)
        {
            base.OnSizeChanged(e);

            Box.Width = Math.Max(20, Width - 14 - 42);
            Box.Left = 14;
            Box.Top = Math.Max(0, (Height - Box.Height) / 2);
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics g = e.Graphics;

            Ui.PaintUnder(this, g);

            g.SmoothingMode = SmoothingMode.AntiAlias;

            RectangleF r = Ui.Box(this);

            using (GraphicsPath p = Ui.Round(r, 8))
            {
                Ui.FillGlass(g, p);

                if (focused)
                {
                    using (Pen halo = new Pen(Color.FromArgb(50, Ui.Accent2), 4f))
                        g.DrawPath(halo, p);
                }

                using (Pen pen = new Pen(focused ? Ui.Accent : Ui.StrokeStrong, 1f))
                    g.DrawPath(pen, p);
            }

            TextRenderer.DrawText(g, Unit, Ui.FSub,
                new Rectangle(Width - 38, 0, 30, Height), focused ? Ui.Accent : Ui.Muted, Ui.Center);
        }
    }

    public class TabState
    {
        public string Id { get; set; } = "";
        public string Title { get; set; } = "";
        public bool Custom { get; set; }
        public List<string> Features { get; set; } = new List<string>();
        public int X { get; set; }
        public int Y { get; set; }
        public bool Closed { get; set; }
        public bool Collapsed { get; set; }
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct MOUSEINPUT
    {
        public int dx;
        public int dy;
        public uint mouseData;
        public uint dwFlags;
        public uint time;
        public IntPtr dwExtraInfo;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct KEYBDINPUT
    {
        public ushort wVk;
        public ushort wScan;
        public uint dwFlags;
        public uint time;
        public IntPtr dwExtraInfo;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct HARDWAREINPUT
    {
        public uint uMsg;
        public ushort wParamL;
        public ushort wParamH;
    }

    [StructLayout(LayoutKind.Explicit)]
    public struct INPUTUnion
    {
        [FieldOffset(0)] public MOUSEINPUT mi;
        [FieldOffset(0)] public KEYBDINPUT ki;
        [FieldOffset(0)] public HARDWAREINPUT hi;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct INPUT
    {
        public uint type;
        public INPUTUnion U;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct MSG
    {
        public IntPtr hwnd;
        public uint message;
        public IntPtr wParam;
        public IntPtr lParam;
        public uint time;
        public Point pt;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct PROCESS_POWER_THROTTLING_STATE
    {
        public uint Version;
        public uint ControlMask;
        public uint StateMask;
    }
    public partial class Form1 : Form
    {
        private const uint MacroMouseMarker = 0xBE11C0DE;
        private static readonly IntPtr MacroMouseMarkerPtr = IntPtr.Size == 4
            ? new IntPtr(unchecked((int)MacroMouseMarker))
            : new IntPtr((long)MacroMouseMarker);
        private const ushort XBUTTON1 = 0x0001;
        private const ushort XBUTTON2 = 0x0002;

        private sealed class DragMacro
        {
            public byte Id;
            public string Title = string.Empty;
            public string Sub = string.Empty;
            public string Flow = string.Empty;

            public volatile Keys ActionKey;
            public volatile Keys ConfirmKey;
            public volatile bool Enabled;
            public volatile int Cap = -1;

            public volatile bool ActionHeld;
            public long LastActionDownTicks;

            public volatile INPUT[] SeqEditDown = new INPUT[0];
            public volatile INPUT[] SeqEditUp = new INPUT[0];
            public volatile INPUT[] SeqConfirmDown = new INPUT[0];
            public volatile INPUT[] SeqConfirmUp = new INPUT[0];

            public INPUT[] ActiveConfirmUp = new INPUT[0];
            public bool ConfirmDown;

            public FpsPicker SegFps = null!;
        }

        private sealed class PostAction
        {
            public byte Kind;
            public bool SprintGate;
            public string Title = string.Empty;
            public string Subtitle = string.Empty;
            public string Icon = string.Empty;
            public string KeyTitle = string.Empty;
            public string DelayTitle = string.Empty;
            public string OnOffHint = string.Empty;
            public string FlowText = string.Empty;

            public volatile Keys Key;
            public volatile Keys ToggleKey;
            public volatile int DelayMs;
            public volatile bool Enabled;
            public volatile bool CapturingKey;
            public volatile bool CapturingToggle;
            public volatile bool ToggleHeld;
            public volatile INPUT[] Seq = Array.Empty<INPUT>();

            public TextBox TxtDelay = null!;
        }

        private sealed class BuildMacro
        {
            public const int Pieces = 4;
            public const int TargetBuildKey = 4;
            public const int TargetWalkKey = 6;

            public static readonly string[] Names = { "Parede", "Rampa", "Cone", "Chão" };

            public volatile bool Enabled;
            public volatile Keys BuildKey = Keys.None;
            public volatile int DelayMs;

            public volatile bool WalkEnabled;
            public volatile Keys WalkKey = Keys.None;

            public bool WalkHeld;
            public long WalkLastDownTicks;

            public volatile int CapturingTarget = -1;

            public volatile INPUT[] DownSeq = Array.Empty<INPUT>();
            public volatile INPUT[] UpSeq = Array.Empty<INPUT>();

            public readonly Keys[] PieceKeys = { Keys.None, Keys.None, Keys.None, Keys.None };

            public readonly bool[] Held = new bool[Pieces];
            public readonly long[] LastDownTicks = new long[Pieces];

            public TextBox TxtDelay = null!;
        }
        private const byte K_ConfirmDown = 0;
        private const byte K_BuildDown = 2;
        private const byte K_BuildUp = 30;
        private const byte K_ScrollEditDown = 40;
        private const byte K_ScrollEditUp = 41;
        private const byte K_ScrollResetDown = 42;
        private const byte K_ScrollResetUp = 43;
        private const byte K_AutoEditDown = 20;
        private const byte K_AutoEditUp = 21;
        private const byte K_AutoConfirmDown = 22;
        private const byte K_AutoConfirmUp = 23;
        private const byte K_AutoCycle = 24;
        private const byte K_ExtraBase = 10;

        private readonly BuildMacro build = new BuildMacro();

        private readonly DragMacro[] drags =
        {
            new DragMacro
            {
                Id = 0,
                Title = "Drag Edit",
                Sub = "Mais rápido. Mais limpo.",
                Flow = "Aperta a tecla de edit  →  segura Confirmar edição  →  solta a tecla de edit  →  solta Confirmar edição"
            }
        };

        private readonly PostAction[] extras =
        {
            new PostAction
            {
                Kind = K_ExtraBase,
                Title = "Pump Pullout",
                Subtitle = "Puxa sua arma ou picareta ao soltar a confirmação.",
                Icon = "⚡",
                KeyTitle = "Tecla para puxar ao editar",
                DelayTitle = "Delay",
                OnOffHint = "Puxa sua arma ou picareta ao soltar a confirmação",
                FlowText = "Aperta a tecla de edit  →  segura Confirmar edição  →  solta Confirmar edição  →  tecla para puxar ao editar",
                Key = Keys.D2,
                ToggleKey = Keys.F7
            },
            new PostAction
            {
                Kind = K_ExtraBase + 1,
                SprintGate = true,
                Title = "Sprint for Building",
                Subtitle = "Taps Sprint after a build action.",
                Icon = "➤",
                KeyTitle = "Tecla do sprint",
                DelayTitle = "Delay",
                OnOffHint = "Taps Sprint after a build action",
                FlowText = "Select or place a build  →  tap Sprint",
                Key = Keys.ShiftKey,
                ToggleKey = Keys.F6
            }
        };

        private volatile int baseDelayMs = 0;
        private volatile int spinWindowMs = 150;
        private volatile bool useRawMouse = true;
        private volatile bool hotWhileActive = false;
        private readonly object sendLock = new object();
        private volatile bool senderWaiting = false;

        private static readonly int[] FpsOptions = { 60, 120, 144, 165, 240, 360, 500 };
        private volatile int targetFps = 144;
        private volatile Keys menuKey = Keys.None;
        private volatile bool capturingMenu;
        private bool menuHeld;

        private volatile bool onlyInFortnite = true;
        private volatile bool closeWhenFortniteCloses;
        private bool fortniteSeenSinceMonitoring;
        private int fortniteMissingSamples;
        private readonly System.Windows.Forms.Timer fortniteExitTimer = new System.Windows.Forms.Timer { Interval = 1000 };
        private volatile bool gameFocused = false;
        private int physicalMouseButtons;
        private static readonly string configDir =
            Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData), "BEH macro");

        private readonly string configFilePath = Path.Combine(configDir, "config.json");
        private readonly string legacyConfigPath =
            Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "config.json");

        private const byte CmdPress = 0;
        private const byte CmdRelease = 1;
        private const byte CmdBuildPress = 2;
        private const byte CmdBuildRelease = 3;
        private const byte CmdAutoPress = 4;
        private const byte CmdAutoRelease = 5;
        private const byte CmdSprint = 6;
        private const byte CmdScrollReset = 7;
        private const byte CmdScrollCancel = 8;

        private struct Cmd
        {
            public byte type;
            public byte prof;
            public long time;
        }

        private struct Sched
        {
            public long due;
            public byte kind;
            public byte prof;
            public long order;
        }

        private readonly ConcurrentQueue<Cmd> inbox = new ConcurrentQueue<Cmd>();
        private readonly AutoResetEvent wake = new AutoResetEvent(false);
        private volatile bool stopping = false;

        private readonly List<Sched> timeline = new List<Sched>(64);
        private long timelineOrder = 0;

        private long lastActivity = 0;

        private bool buildDown = false;
        private long buildDownStartedTicks;

        private static readonly long StaleRepeatTicks = 100L * Stopwatch.Frequency / 1000L;

        private Thread senderThread;
        private Thread hookThread;
        private uint hookThreadId;
        private IntPtr hookModule = IntPtr.Zero;

        private const double DeadlineSpinMs = 3.0;
        private const int RapidWarmMs = 2000;

        private INPUT[] activeBuildUpSeq = new INPUT[0];

        private delegate IntPtr LowLevelProc(int nCode, IntPtr wParam, IntPtr lParam);

        private delegate void WinEventDelegate(
            IntPtr hWinEventHook, uint eventType, IntPtr hwnd,
            int idObject, int idChild, uint dwEventThread, uint dwmsEventTime);

        private LowLevelProc keyboardProc = null!;
        private LowLevelProc mouseProc = null!;
        private WinEventDelegate foregroundProc = null!;

        private IntPtr keyboardHook = IntPtr.Zero;
        private IntPtr mouseHook = IntPtr.Zero;
        private IntPtr foregroundHook = IntPtr.Zero;

        private volatile bool mouseHookInputActive = false;

        [DllImport("user32.dll", SetLastError = true)]
        private static extern uint SendInput(uint nInputs, INPUT[] pInputs, int cbSize);

        private static readonly int InputSize = Marshal.SizeOf(typeof(INPUT));

        [DllImport("user32.dll", SetLastError = true)]
        private static extern IntPtr SetWindowsHookEx(int idHook, LowLevelProc lpfn, IntPtr hMod, uint dwThreadId);

        [DllImport("user32.dll", SetLastError = true)]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool UnhookWindowsHookEx(IntPtr hhk);

        [DllImport("user32.dll")]
        private static extern IntPtr CallNextHookEx(IntPtr hhk, int nCode, IntPtr wParam, IntPtr lParam);

        [DllImport("user32.dll")]
        private static extern IntPtr SetWinEventHook(
            uint eventMin, uint eventMax, IntPtr hmodWinEventProc,
            WinEventDelegate lpfnWinEventProc, uint idProcess, uint idThread, uint dwFlags);

        [DllImport("user32.dll")]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool UnhookWinEvent(IntPtr hWinEventHook);

        [DllImport("user32.dll")]
        private static extern int GetMessage(out MSG lpMsg, IntPtr hWnd, uint wMsgFilterMin, uint wMsgFilterMax);

        [DllImport("user32.dll")]
        private static extern bool PostThreadMessage(uint idThread, uint msg, IntPtr wParam, IntPtr lParam);

        [DllImport("user32.dll")]
        private static extern IntPtr GetForegroundWindow();

        [DllImport("user32.dll")]
        private static extern short GetAsyncKeyState(int vKey);

        [DllImport("user32.dll")]
        private static extern uint GetWindowThreadProcessId(IntPtr hWnd, out uint lpdwProcessId);

        [DllImport("user32.dll")]
        private static extern uint MapVirtualKey(uint uCode, uint uMapType);

        [DllImport("user32.dll")]
        private static extern bool ReleaseCapture();

        [DllImport("user32.dll")]
        private static extern IntPtr SendMessage(IntPtr hWnd, int msg, int wParam, int lParam);

        [DllImport("user32.dll")]
        private static extern bool SetForegroundWindow(IntPtr hWnd);

        [DllImport("kernel32.dll")]
        private static extern uint GetCurrentThreadId();

        [DllImport("kernel32.dll", CharSet = CharSet.Unicode)]
        private static extern IntPtr GetModuleHandle(string lpModuleName);

        [DllImport("kernel32.dll", SetLastError = true)]
        private static extern IntPtr OpenProcess(uint dwDesiredAccess, bool bInheritHandle, uint dwProcessId);

        [DllImport("kernel32.dll", SetLastError = true)]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool CloseHandle(IntPtr hObject);

        [DllImport("kernel32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool QueryFullProcessImageName(
            IntPtr hProcess, uint dwFlags, StringBuilder lpExeName, ref uint lpdwSize);

        [DllImport("kernel32.dll", SetLastError = true)]
        private static extern bool SetProcessInformation(
            IntPtr hProcess, int processInformationClass,
            ref PROCESS_POWER_THROTTLING_STATE info, int size);

        [DllImport("winmm.dll")]
        private static extern uint timeBeginPeriod(uint uMilliseconds);

        [DllImport("winmm.dll")]
        private static extern uint timeEndPeriod(uint uMilliseconds);

        [DllImport("avrt.dll", CharSet = CharSet.Unicode, SetLastError = true)]
        private static extern IntPtr AvSetMmThreadCharacteristics(string taskName, ref uint taskIndex);

        [DllImport("avrt.dll", SetLastError = true)]
        private static extern bool AvRevertMmThreadCharacteristics(IntPtr avrtHandle);

        [StructLayout(LayoutKind.Sequential)]
        private struct RAWINPUTDEVICE
        {
            public ushort usUsagePage;
            public ushort usUsage;
            public uint dwFlags;
            public IntPtr hwndTarget;
        }

        [DllImport("user32.dll", SetLastError = true)]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool RegisterRawInputDevices(
            RAWINPUTDEVICE[] pRawInputDevices, uint uiNumDevices, uint cbSize);

        [DllImport("user32.dll")]
        private static extern uint GetRawInputData(
            IntPtr hRawInput, uint uiCommand, IntPtr pData, ref uint pcbSize, uint cbSizeHeader);

        [DllImport("user32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
        private static extern IntPtr CreateWindowEx(
            uint dwExStyle, string lpClassName, string lpWindowName, uint dwStyle,
            int x, int y, int nWidth, int nHeight,
            IntPtr hWndParent, IntPtr hMenu, IntPtr hInstance, IntPtr lpParam);

        [DllImport("user32.dll")]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool DestroyWindow(IntPtr hWnd);

        [DllImport("user32.dll")]
        private static extern IntPtr DispatchMessage(ref MSG lpMsg);

        private const uint WM_INPUT = 0x00FF;
        private const uint RID_INPUT = 0x10003;
        private const uint RIDEV_REMOVE = 0x00000001;
        private const uint RIDEV_INPUTSINK = 0x00000100;

        private IntPtr rawWindow = IntPtr.Zero;
        private IntPtr rawBuf = IntPtr.Zero;
        private bool rawRegistered = false;

        private const int WH_KEYBOARD_LL = 13;
        private const int WH_MOUSE_LL = 14;

        private const int WM_KEYDOWN = 0x0100;
        private const int WM_KEYUP = 0x0101;
        private const int WM_SYSKEYDOWN = 0x0104;
        private const int WM_SYSKEYUP = 0x0105;

        private const int WM_LBUTTONDOWN = 0x0201;
        private const int WM_LBUTTONUP = 0x0202;
        private const int WM_RBUTTONDOWN = 0x0204;
        private const int WM_RBUTTONUP = 0x0205;
        private const int WM_MBUTTONDOWN = 0x0207;
        private const int WM_MBUTTONUP = 0x0208;
        private const int WM_XBUTTONDOWN = 0x020B;
        private const int WM_XBUTTONUP = 0x020C;
        private const int WM_MOUSEWHEEL = 0x020A;

        private const uint WM_QUIT = 0x0012;
        private const uint WM_REFRESH_HOOKS = 0x8001;

        private const uint LLKHF_INJECTED = 0x10;
        private const uint LLMHF_INJECTED = 0x01;

        private const uint EVENT_SYSTEM_FOREGROUND = 0x0003;
        private const uint WINEVENT_OUTOFCONTEXT = 0x0000;

        private const uint PROCESS_QUERY_LIMITED_INFORMATION = 0x1000;

        private const uint INPUT_MOUSE = 0;
        private const uint INPUT_KEYBOARD = 1;

        private const uint KEYEVENTF_EXTENDEDKEY = 0x0001;
        private const uint KEYEVENTF_KEYUP = 0x0002;
        private const uint KEYEVENTF_SCANCODE = 0x0008;

        private readonly ToolTip tips = new ToolTip();

        public Form1()
        {
            try
            {
                Application.ThreadException += (s, e) => LogError(e.Exception);
                AppDomain.CurrentDomain.UnhandledException += (s, e) =>
                {
                    if (e.ExceptionObject is Exception ex)
                        LogError(ex);
                    else
                        LogError(new Exception("Unhandled non-exception object."));
                };
            }
            catch
            {
            }

            try
            {
                this.Icon = Icon.ExtractAssociatedIcon(Application.ExecutablePath);
            }
            catch
            {
            }

            LoadSavedSettings();

            foreach (DragMacro d in drags)
                RefreshDragSeqs(d);

            foreach (PostAction pa in extras)
                pa.Seq = BuildInputSeq(pa.Key);

            RefreshBuildSeq();
            RefreshGhostSeqs();
            RefreshResetScrollSeqs();

            try
            {
                InitializeInterface();
            }
            catch (Exception ex)
            {
                LogError(ex);

                try
                {
                    MessageBox.Show(
                        (language == "pt"
                            ? "O BEH macro não conseguiu montar parte da interface:\n\n"
                            : "BEH macro could not build part of its interface:\n\n") + ex.Message +
                        (language == "pt" ? "\n\nDetalhes salvos em:\n" : "\n\nDetails saved in:\n") +
                        Path.Combine(configDir, "error.log"),
                        "BEH macro", MessageBoxButtons.OK, MessageBoxIcon.Error);
                }
                catch
                {
                }
            }

            BoostTimingAndPriority();

            senderThread = new Thread(SenderLoop)
            {
                IsBackground = true,
                Priority = ThreadPriority.Highest,
                Name = "MacroSender"
            };
            senderThread.Start();

            hookThread = new Thread(HookThreadMain)
            {
                IsBackground = true,
                Priority = ThreadPriority.Highest,
                Name = "MacroHooks"
            };
            hookThread.Start();
        }

        private void BoostTimingAndPriority()
        {
            try { timeBeginPeriod(1); } catch { }

            try { Process.GetCurrentProcess().PriorityClass = ProcessPriorityClass.AboveNormal; } catch { }

            try { Thread.CurrentThread.Priority = ThreadPriority.BelowNormal; } catch { }

            try { GCSettings.LatencyMode = GCLatencyMode.SustainedLowLatency; } catch { }

            try
            {
                var state = new PROCESS_POWER_THROTTLING_STATE
                {
                    Version = 1,
                    ControlMask = 0x1 | 0x4,
                    StateMask = 0
                };

                SetProcessInformation(
                    Process.GetCurrentProcess().Handle,
                    4,
                    ref state,
                    Marshal.SizeOf(typeof(PROCESS_POWER_THROTTLING_STATE)));
            }
            catch
            {
            }
        }

        private static IntPtr EnterGameScheduling()
        {
            try
            {
                uint index = 0;
                return AvSetMmThreadCharacteristics("Games", ref index);
            }
            catch
            {
                return IntPtr.Zero;
            }
        }

        private static void LeaveGameScheduling(IntPtr handle)
        {
            try
            {
                if (handle != IntPtr.Zero)
                    AvRevertMmThreadCharacteristics(handle);
            }
            catch
            {
            }
        }
        private static int NormalizeFps(int v)
        {
            if (v <= 0)
                return 144;

            int best = 144;
            int bestDiff = int.MaxValue;

            foreach (int o in FpsOptions)
            {
                int diff = Math.Abs(o - v);

                if (diff < bestDiff)
                {
                    bestDiff = diff;
                    best = o;
                }
            }

            return best;
        }
        private int DragDelayMs()
        {
            int fps = NormalizeFps(targetFps);
            int oneFrameMs = (int)Math.Ceiling(1000d / fps);
            return Math.Max(5, oneFrameMs + 2);
        }

        private void SetTargetFps(int fps)
        {
            targetFps = NormalizeFps(fps);

            SaveSettings();

            RunUi(UpdateAllStatus);
        }

        private void LoadSavedSettings()
        {
            bool hasExistingSettings = File.Exists(configFilePath) || File.Exists(legacyConfigPath);
            try
            {
                string? path = File.Exists(configFilePath) ? configFilePath
                            : (File.Exists(legacyConfigPath) ? legacyConfigPath : null);

                if (path != null)
                {
                    string json = File.ReadAllText(path);
                    var s = JsonSerializer.Deserialize<AppSettings>(json);

                    if (s != null)
                    {
                        ApplySettings(s);
                        if (string.IsNullOrWhiteSpace(s.Language))
                            language = "en";

                        if (sanitizedKeys)
                            SaveSettings();

                        return;
                    }
                }
            }
            catch
            {
            }

            var defaults = new AppSettings();
            if (!hasExistingSettings)
            {
                using (var picker = new LanguagePicker())
                {
                    if (picker.ShowDialog() == DialogResult.OK)
                        defaults.Language = picker.SelectedLanguage;
                }
            }
            ApplySettings(defaults);
            SaveSettings();
        }

        private void ApplySettings(AppSettings s)
        {
            language = string.Equals(s.Language, "pt", StringComparison.OrdinalIgnoreCase) ? "pt" : "en";
            savedMainWindowLocation = s.MainWindowX.HasValue && s.MainWindowY.HasValue
                ? new Point(s.MainWindowX.Value, s.MainWindowY.Value)
                : (Point?)null;
            savedPopupPositions = s.PopupPositions ?? new List<PopupState>();
            drags[0].Enabled = s.DragEnabled;
            autos[0].Enabled = s.SingleEnabled;
            autos[1].Enabled = s.DoubleEnabled;
            build.Enabled = s.BuildEnabled;
            build.WalkEnabled = s.WalkEnabled;
            ghostEnabled = s.GhostEnabled && !s.BuildEnabled && !s.WalkEnabled;
            extras[0].Enabled = s.PumpEnabled;
            extras[1].Enabled = s.SprintEnabled;
            drags[0].ActionKey = Normalize((Keys)s.ActionKey);
            drags[0].ConfirmKey = Normalize((Keys)s.ConfirmEditKey);

            onlyInFortnite = s.OnlyInFortnite;
            closeWhenFortniteCloses = s.CloseWhenFortniteCloses;

            menuKey = Normalize((Keys)s.MenuKey);

            autos[0].TriggerKey = Normalize((Keys)s.SingleEditKey);
            autos[1].TriggerKey = Normalize((Keys)s.DoubleEditKey);
            killKey = Normalize((Keys)s.KillKey);
            hideKey = Normalize((Keys)s.HideKey);
            if (IsMouseKey(menuKey)) { menuKey = Keys.None; sanitizedKeys = true; }
            if (IsMouseKey(killKey)) { killKey = Keys.None; sanitizedKeys = true; }
            if (IsMouseKey(hideKey)) { hideKey = Keys.None; sanitizedKeys = true; }
            hideFromTaskbar = s.HideFromTaskbar;
            moveTabsTogether = s.MoveTabsTogether;

            savedTabs = s.Tabs ?? new List<TabState>();

            themeMode = string.Equals(s.Theme, "Dark Glass", StringComparison.OrdinalIgnoreCase) || string.Equals(s.Theme, "Midnight", StringComparison.OrdinalIgnoreCase) ? 3 : string.Equals(s.Theme, "Light Glass", StringComparison.OrdinalIgnoreCase) ? 2 : string.Equals(s.Theme, "Black", StringComparison.OrdinalIgnoreCase) || string.Equals(s.Theme, "Dark", StringComparison.OrdinalIgnoreCase) || string.Equals(s.Theme, "Blue", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
            Ui.SetTheme(themeMode);

            baseDelayMs = Math.Max(0, Math.Min(1000, s.BaseDelayMs));
            spinWindowMs = Math.Max(0, Math.Min(2000, s.SpinWindowMs));
            hotWhileActive = s.RapidTrigger;
            useRawMouse = s.CrosshairPrecision;
            targetFps = NormalizeFps(s.TargetFps);

            LoadExtra(extras[0], s.PumpKey, s.PumpToggleKey, s.PumpDelayMs);
            LoadExtra(extras[1], s.SprintKey, s.SprintToggleKey, s.SprintDelayMs);

            LoadBuild(s);

            resetScrollEnabled = s.ResetScrollEnabled;
            resetScrollKey = Normalize((Keys)s.ResetScrollKey);
            resetScrollUp = s.ResetScrollDirection == 1;
        }

        private static void LoadExtra(PostAction pa, int key, int toggle, int delay)
        {
            pa.Key = Normalize((Keys)key);
            pa.ToggleKey = Normalize((Keys)toggle);
            pa.DelayMs = Math.Max(0, Math.Min(1000, delay));
        }

        private void LoadBuild(AppSettings s)
        {
            build.BuildKey = Normalize((Keys)s.BuildKey);
            build.DelayMs = Math.Max(0, Math.Min(1000, s.BuildDelayMs));

            build.PieceKeys[0] = Normalize((Keys)s.BuildWallKey);
            build.PieceKeys[1] = Normalize((Keys)s.BuildRampKey);
            build.PieceKeys[2] = Normalize((Keys)s.BuildConeKey);
            build.PieceKeys[3] = Normalize((Keys)s.BuildFloorKey);

            build.WalkKey = Normalize((Keys)s.BuildWalkKey);
        }

        private void SaveSettings()
        {
            try
            {
                var s = new AppSettings
                {
                    Language = language,
                    MainWindowX = interfaceReady ? StableMainLocation.X : savedMainWindowLocation?.X,
                    MainWindowY = interfaceReady ? StableMainLocation.Y : savedMainWindowLocation?.Y,
                    PopupPositions = CapturePopupPositions(),
                    DragEnabled = drags[0].Enabled,
                    SingleEnabled = autos[0].Enabled,
                    DoubleEnabled = autos[1].Enabled,
                    BuildEnabled = build.Enabled,
                    WalkEnabled = build.WalkEnabled,
                    GhostEnabled = ghostEnabled,
                    SprintEnabled = extras[1].Enabled,
                    PumpEnabled = extras[0].Enabled,
                    ActionKey = (int)drags[0].ActionKey,
                    ConfirmEditKey = (int)drags[0].ConfirmKey,

                    OnlyInFortnite = onlyInFortnite,
                    MenuKey = (int)menuKey,
                    SingleEditKey = (int)autos[0].TriggerKey,
                    DoubleEditKey = (int)autos[1].TriggerKey,
                    KillKey = (int)killKey,
                    HideKey = (int)hideKey,
                    HideFromTaskbar = hideFromTaskbar,
                    MoveTabsTogether = moveTabsTogether,
                    Theme = themeMode == 3 ? "Dark Glass" : themeMode == 2 ? "Light Glass" : themeMode == 1 ? "Black" : "Light",
                    Tabs = CaptureTabs(),
                    BaseDelayMs = baseDelayMs,
                    SpinWindowMs = spinWindowMs,
                    RapidTrigger = hotWhileActive,
                    CrosshairPrecision = useRawMouse,
                    TargetFps = targetFps,

                    PumpKey = (int)extras[0].Key,
                    PumpToggleKey = (int)extras[0].ToggleKey,
                    PumpDelayMs = extras[0].DelayMs,

                    SprintKey = (int)extras[1].Key,
                    SprintToggleKey = (int)extras[1].ToggleKey,
                    SprintDelayMs = extras[1].DelayMs,
                    CloseWhenFortniteCloses = closeWhenFortniteCloses,

                    BuildKey = (int)build.BuildKey,
                    BuildDelayMs = build.DelayMs,

                    BuildWallKey = (int)build.PieceKeys[0],
                    BuildRampKey = (int)build.PieceKeys[1],
                    BuildConeKey = (int)build.PieceKeys[2],
                    BuildFloorKey = (int)build.PieceKeys[3],

                    BuildWalkKey = (int)build.WalkKey,

                    ResetScrollEnabled = resetScrollEnabled,
                    ResetScrollKey = (int)resetScrollKey,
                    ResetScrollDirection = resetScrollUp ? 1 : 0
                };

                string json = JsonSerializer.Serialize(
                    s, new JsonSerializerOptions { WriteIndented = true });

                Directory.CreateDirectory(configDir);
                File.WriteAllText(configFilePath, json);
            }
            catch
            {
            }
        }

        private static Keys Normalize(Keys k)
        {
            switch (k)
            {
                case Keys.LShiftKey:
                case Keys.RShiftKey:
                    return Keys.ShiftKey;

                case Keys.LControlKey:
                case Keys.RControlKey:
                    return Keys.ControlKey;

                case Keys.LMenu:
                case Keys.RMenu:
                    return Keys.Menu;

                default:
                    return k;
            }
        }

        private static string KeyName(Keys k)
        {
            switch (k)
            {
                case Keys.None: return "—";
                case Keys.LButton: return "Mouse 1";
                case Keys.RButton: return "Mouse 2";
                case Keys.MButton: return "Mouse 3";
                case Keys.XButton1: return "Mouse 4";
                case Keys.XButton2: return "Mouse 5";
                case Keys.ShiftKey: return "Shift";
                case Keys.ControlKey: return "Ctrl";
                case Keys.Menu: return "Alt";
                case Keys.Capital: return "CapsLock";
                case Keys.Back: return "Backspace";

                default:
                    if (k >= Keys.D0 && k <= Keys.D9)
                        return (k - Keys.D0).ToString();

                    return k.ToString();
            }
        }
        private static void LogError(Exception ex)
        {
            try
            {
                Directory.CreateDirectory(configDir);

                File.AppendAllText(Path.Combine(configDir, "error.log"),
                    DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss") + Environment.NewLine +
                    ex.ToString() + Environment.NewLine + Environment.NewLine);
            }
            catch
            {
            }
        }

        private void RunUi(Action a)
        {
            if (IsHandleCreated && !IsDisposed)
            {
                try
                {
                    BeginInvoke(new Action(() =>
                    {
                        try { a(); }
                        catch (Exception ex) { LogError(ex); }
                    }));
                }
                catch
                {
                }
            }
        }

        private void UpdateFortniteMonitor()
        {
            fortniteSeenSinceMonitoring = false;
            fortniteMissingSamples = 0;

            if (closeWhenFortniteCloses)
                fortniteExitTimer.Start();
            else
                fortniteExitTimer.Stop();
        }

        private void FortniteExitTick(object? sender, EventArgs e)
        {
            if (!closeWhenFortniteCloses)
            {
                fortniteExitTimer.Stop();
                return;
            }

            if (IsFortniteRunning())
            {
                fortniteSeenSinceMonitoring = true;
                fortniteMissingSamples = 0;
                return;
            }
            if (!fortniteSeenSinceMonitoring)
                return;

            fortniteMissingSamples++;

            if (fortniteMissingSamples >= 3)
            {
                fortniteExitTimer.Stop();
                Close();
            }
        }
        private static bool IsFortniteRunning()
        {
            try
            {
                Process[] list = Process.GetProcessesByName("FortniteClient-Win64-Shipping");
                bool running = list.Length > 0;

                foreach (Process p in list)
                    p.Dispose();

                return running;
            }
            catch
            {
                return false;
            }
        }

        private const int FxSlide = WindowFx.Slide;
        private const double FxMs = WindowFx.DurationMs;

        private System.Windows.Forms.Timer fxTimer = null!;
        private bool fxShowing = true;
        private float fxT = 0f;
        private long fxLast;
        private Point fxHome;
        private Point? savedMainWindowLocation;
        private bool interfaceReady;

        private Point StableMainLocation
        {
            get
            {
                if (!interfaceReady || fxTimer == null)
                    return Location;
                return fxTimer.Enabled || !Visible || fxT < 0.999f ? fxHome : Location;
            }
        }

        private void ToggleMenu()
        {
            if (Visible && fxShowing)
                HideMenu();
            else
                ShowMenu();
        }

        private void ShowMenu()
        {
            if (WindowState == FormWindowState.Minimized)
                WindowState = FormWindowState.Normal;

            if (!Visible)
            {
                IntPtr fg = GetForegroundWindow();

                if (fg != IntPtr.Zero && fg != Handle)
                    prevForeground = fg;

                fxT = 0f;
                Opacity = 0;
                Location = new Point(fxHome.X, fxHome.Y + FxSlide);
                Show();
            }

            TopMost = true;
            BringToFront();

            try { SetForegroundWindow(Handle); } catch { }

            Activate();
            ShowOpenPanels();

            StartFx(true);
        }

        private void ShowOpenPanels()
        {
            foreach (TabInfo tab in tabs)
                if (!tab.Closed && !tab.Panel.IsDisposed && (!tab.Panel.Visible || tab.Panel.IsHiding))
                    tab.Panel.AnimateShow(this);
        }

        private void HideMenu()
        {
            if (fxT >= 1f)
                fxHome = Location;

            HidePopups();
            foreach (TabInfo tab in tabs)
                if (!tab.Panel.IsDisposed)
                    tab.Panel.AnimateHide();

            StartFx(false);
        }

        private void StartFx(bool show)
        {
            if (fxTimer == null)
                return;

            fxShowing = show;
            fxLast = Stopwatch.GetTimestamp();

            if (!fxTimer.Enabled)
                fxTimer.Start();
        }

        private void FxTick()
        {
            long now = Stopwatch.GetTimestamp();
            double dt = (now - fxLast) * 1000.0 / Stopwatch.Frequency;
            fxLast = now;

            float step = (float)(dt / FxMs);

            fxT += fxShowing ? step : -step;

            if (fxT > 1f) fxT = 1f;
            if (fxT < 0f) fxT = 0f;
            float e = (float)WindowFx.EaseOutCubic(fxT);

            Opacity = e;
            Location = new Point(fxHome.X, fxHome.Y + (int)Math.Round((1f - e) * FxSlide));

            if (fxShowing && fxT >= 1f)
            {
                fxTimer.Stop();
                Opacity = 1;
                Location = fxHome;
            }
            else if (!fxShowing && fxT <= 0f)
            {
                fxTimer.Stop();

                bool wasActive = GetForegroundWindow() == Handle;

                Hide();

                if (wasActive)
                    RestoreForeground();

                Opacity = 0;
                Location = fxHome;
            }
        }

        protected override void OnShown(EventArgs e)
        {
            base.OnShown(e);
            ShowOpenPanels();
            if (fxTimer == null)
            {
                Opacity = 1;
                return;
            }
            System.Windows.Forms.Timer failSafe = new System.Windows.Forms.Timer { Interval = 2000 };

            failSafe.Tick += (s2, e2) =>
            {
                failSafe.Stop();
                failSafe.Dispose();

                if (Visible && fxShowing && Opacity < 1)
                {
                    Opacity = 1;
                    Location = fxHome;
                }
            };

            failSafe.Start();
            fxT = 0f;
            Opacity = 0;
            Location = new Point(fxHome.X, fxHome.Y + FxSlide);
            StartFx(true);

            if (hideFromTaskbar)
                ApplyTaskbarVisibility();
        }

        private IntPtr prevForeground = IntPtr.Zero;
        private void RestoreForeground()
        {
            try
            {
                if (prevForeground != IntPtr.Zero && IsWindow(prevForeground))
                    SetForegroundWindow(prevForeground);
            }
            catch
            {
            }
        }

        private void StartWindowDrag()
        {
            ReleaseCapture();
            SendMessage(Handle, 0xA1, 2, 0);
            fxHome = Location;
            previousMainLocation = Location;
            SaveSettings();
        }

        private void SyncTabsWithMainLocation(object? sender, EventArgs e)
        {
            Point current = Location;
            Point delta = new Point(current.X - previousMainLocation.X, current.Y - previousMainLocation.Y);
            previousMainLocation = current;

            if (!moveTabsTogether || syncingTabsToMain || delta.IsEmpty || fxTimer == null || fxTimer.Enabled || fxT < 0.999f)
                return;

            syncingTabsToMain = true;
            try
            {
                foreach (TabInfo tab in tabs)
                    if (!tab.Panel.IsDisposed)
                        tab.Panel.MoveBy(delta);
            }
            finally
            {
                syncingTabsToMain = false;
            }
        }

        private void UpdateMenuHint()
        {
            if (sidebar != null)
                sidebar.Hint = KeyName(menuKey) + " " + TText("opens / closes menu");
        }

        private void StartMenuCapture()
        {
            CancelAllCaptures();

            capturingMenu = true;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private const int WinW = 1284;
        private const int WinH = 700;
        private const int Pad = 8;
        private const int SideW = 220;
        private const int SideH = 560;
        private const int PanW = 250;
        private const int PanGap = 12;
        private const int RowH = 34;
        private const int RowGap = 6;
        private const int RowInset = 8;
        private const int PopupW = 560;
        private const int MW = 560;
        private const int MH = 700;

        [DllImport("user32.dll")]
        private static extern int GetWindowLong(IntPtr hWnd, int nIndex);

        [DllImport("user32.dll")]
        private static extern int SetWindowLong(IntPtr hWnd, int nIndex, int dwNewLong);

        [DllImport("user32.dll", SetLastError = true)]
        private static extern bool SetWindowPos(IntPtr hWnd, IntPtr hWndInsertAfter, int x, int y, int cx, int cy, uint flags);

        [DllImport("user32.dll")]
        private static extern bool IsWindow(IntPtr hWnd);

        private NotifyIcon tray = null!;
        private ContextMenuStrip trayMenu = null!;
        private SidebarCard sidebar = null!;

        private readonly List<PopupCard> popups = new List<PopupCard>();

        private PopupCard popupBuild = null!;
        private PopupCard popupSprint = null!;
        private PopupCard popupPump = null!;
        private PopupCard popupResetScroll = null!;
        private PopupCard settingsModal = null!;
        private PopupCard openPopup = null!;

        private TabBar settingsTabs = null!;
        private TabBar tabTheme = null!;
        private TabBar languageBar = null!;
        private TextLabel lblFpsInfo = null!;
        private CheckRow chkOnly = null!;
        private CheckRow chkHide = null!;
        private CheckRow chkCloseWithFortnite = null!;
        private CheckRow chkPrecision = null!;
        private CheckRow chkRapid = null!;
        private CheckRow chkMoveTabsTogether = null!;

        private readonly List<Control>[] tabPages =
        {
            new List<Control>(), new List<Control>(), new List<Control>()
        };

        private sealed class RowParts
        {
            public Segmented Seg = null!;
            public PanelCard Panel = null!;
        }
        private sealed class Feature
        {
            public string Id = string.Empty;
            public string Title = string.Empty;
            public string Help = string.Empty;
            public Func<bool> Enabled = null!;
            public Action<bool> SetEnabled = null!;
            public Func<Keys> Key = null!;
            public Func<bool> Waiting = null!;
            public Action Change = null!;
            public Action Clear = null!;
            public Action<PanelCard> Dots = null!;
            public string? ChipTip;

            public readonly List<RowParts> Rows = new List<RowParts>();
        }
        private sealed class TabInfo
        {
            public string Id = string.Empty;
            public string Title = string.Empty;
            public string Glyph = string.Empty;
            public bool Custom;
            public bool Closed;
            public List<string> Features = new List<string>();
            public PanelCard Panel = null!;
            public NavItem Nav = null!;
        }

        private const int MaxCustomTabs = 3;

        private const string PlaceTip =
            "Shared Place Build key  |  Click: change  |  Right click: remove";

        private readonly List<Feature> features = new List<Feature>();
        private readonly List<TabInfo> tabs = new List<TabInfo>();
        private List<TabState> savedTabs = new List<TabState>();

        private NavItem navNewTab = null!;
        private PopupCard newTabModal = null!;
        private Field txtTabName = null!;
        private TextLabel lblNewTabMsg = null!;
        private readonly List<CheckRow> chkFeatures = new List<CheckRow>();

        private Feature? FindFeature(string id)
        {
            foreach (Feature f in features)
            {
                if (f.Id == id)
                    return f;
            }

            return null;
        }
        private RowParts AddRow(PanelCard panel, int index, Feature f)
        {
            int w = PanW - 2 * RowInset;

            FeatureRow row = new FeatureRow
            {
                Title = TText(f.Title),
                Bounds = new Rectangle(RowInset, PanelCard.HeaderH + index * (RowH + RowGap), w, RowH)
            };

            Func<string> helpText = () => TText(f.Help);
            bool helpTipVisible = false;
            row.MouseMove += (s, e) =>
            {
                bool overInfo = row.IsInfoHit(e.Location);
                row.Cursor = overInfo ? Cursors.Help : Cursors.Default;
                if (overInfo && !helpTipVisible)
                {
                    tips.Show(helpText(), row, e.X + 10, e.Y + 16, 6000);
                    helpTipVisible = true;
                }
                else if (!overInfo && helpTipVisible)
                {
                    tips.Hide(row);
                    helpTipVisible = false;
                }
            };
            row.MouseLeave += (s, e) =>
            {
                tips.Hide(row);
                helpTipVisible = false;
                row.Cursor = Cursors.Default;
            };
            row.MouseClick += (s, e) =>
            {
                if (row.IsInfoHit(e.Location))
                    tips.Show(helpText(), row, e.X + 10, e.Y + 16, 6000);
            };

            Segmented seg = new Segmented
            {
                Bounds = new Rectangle(w - 68, (RowH - 18) / 2, 34, 18)
            };

            seg.Toggled += on => f.SetEnabled(on);

            DotsButton dots = new DotsButton
            {
                Bounds = new Rectangle(w - 22, (RowH - 22) / 2, 18, 22)
            };

            dots.Click += (s, e) => f.Dots(panel);
            tips.SetToolTip(dots, TText("Settings"));

            row.Controls.Add(seg);
            row.Controls.Add(dots);

            row.TextWidth = seg.Left - 8;

            panel.Controls.Add(row);

            RowParts parts = new RowParts { Seg = seg, Panel = panel };
            f.Rows.Add(parts);

            return parts;
        }
        private NavItem AddNav(Control parent, string text, string glyph, int y, bool tinted, bool dashed,
            Action onClick, Action? onRight = null)
        {
            NavItem n = new NavItem
            {
                Text = TText(text),
                Glyph = glyph,
                Tinted = tinted,
                Dashed = dashed,
                Bounds = new Rectangle(10, y, SideW - 20, 36)
            };

            n.MouseUp += (s, e) =>
            {
                if (!n.ClientRectangle.Contains(e.Location))
                    return;

                if (e.Button == MouseButtons.Left)
                {
                    onClick();
                }
                else if (e.Button == MouseButtons.Right)
                {
                    if (onRight != null) onRight();
                }
            };

            parent.Controls.Add(n);

            return n;
        }

        private PopupCard NewPopup(string title, int width = PopupW)
        {
            PopupCard p = new PopupCard
            {
                Name = title,
                Title = TText(title),
                Language = language,
                Size = new Size(width, 60)
            };

            PopupState? saved = savedPopupPositions.Find(x => string.Equals(x.Id, title, StringComparison.Ordinal));
            if (saved != null)
            {
                Rectangle desktop = SystemInformation.VirtualScreen;
                int sx = Location.X + saved.X;
                int sy = Location.Y + saved.Y;
                p.Location = new Point(
                    Math.Max(desktop.Left, Math.Min(sx, desktop.Right - p.Width)),
                    Math.Max(desktop.Top, Math.Min(sy, desktop.Bottom - p.Height)));
                p.HasSavedLocation = true;
            }

            p.KeyDown += (s, e) =>
            {
                if (e.KeyCode == Keys.Escape)
                {
                    HidePopups();
                    e.Handled = true;
                }
            };

            GlassButton close = new GlassButton
            {
                Style = BtnStyle.Icon,
                Bounds = new Rectangle(width - 44, 8, 30, 28)
            };

            close.Click += (s, e) => HidePopups();
            p.Controls.Add(close);

            popups.Add(p);

            return p;
        }

        private RowCard PopupRow(PopupCard p, string title, string sub)
        {
            RowCard c = new RowCard
            {
                Title = TText(title),
                Subtitle = TText(sub),
                Bounds = new Rectangle(12, p.NextY, PopupW - 24, 46)
            };

            c.TextWidth = c.Width - 28;

            p.Controls.Add(c);

            p.NextY += 52;
            p.Height = p.NextY + 6;

            return c;
        }

        private void HidePopups()
        {
            bool hadVisiblePopup = false;
            foreach (PopupCard p in popups)
            {
                hadVisiblePopup |= p.Visible;
                p.AnimateHide();
            }

            openPopup = null!;
            if (hadVisiblePopup)
                SaveSettings();
        }

        private void TogglePopup(PopupCard p, int ax, int ay)
        {
            bool same = openPopup == p && p.Visible;

            HidePopups();

            if (same)
                return;

            Point screenPoint = new Point(ax, ay);
            Rectangle desktop = SystemInformation.VirtualScreen;
            int x = Math.Max(desktop.Left, Math.Min(screenPoint.X, desktop.Right - p.Width));
            int y = Math.Max(desktop.Top, Math.Min(screenPoint.Y, desktop.Bottom - p.Height));

            if (!p.HasSavedLocation)
            {
                p.Location = new Point(x, y);
                p.HasSavedLocation = true;
            }
            p.AnimateShow(this);
            p.BringToFront();

            openPopup = p;
            SaveSettings();
        }

        private List<PopupState> CapturePopupPositions()
        {
            if (popups.Count == 0)
                return new List<PopupState>(savedPopupPositions);

            var result = new List<PopupState>();
            foreach (PopupCard p in popups)
            {
                if (!p.HasSavedLocation || p.IsDisposed)
                    continue;

                result.Add(new PopupState
                {
                    Id = p.Name,
                    X = p.StableLocation.X - StableMainLocation.X,
                    Y = p.StableLocation.Y - StableMainLocation.Y
                });
            }
            return result;
        }

        private TextBox DelayControl(RowCard card, int value, Action<int> onValue, int max = 1000, string unit = "ms")
        {
            int w = 120;
            int h = 36;

            Field f = new Field
            {
                Bounds = new Rectangle(card.Width - 14 - w, (card.Height - h) / 2, w, h)
            };

            f.Unit = unit;
            f.Box.TabStop = false;
            f.Box.Text = value.ToString();

            f.Box.KeyPress += (s, e) =>
            {
                if (!char.IsControl(e.KeyChar) && !char.IsDigit(e.KeyChar))
                    e.Handled = true;
            };

            f.Box.TextChanged += (s, e) =>
            {
                int v;

                if (int.TryParse(f.Box.Text, out v))
                    onValue(Math.Max(0, Math.Min(v, max)));
                else if (string.IsNullOrWhiteSpace(f.Box.Text))
                    onValue(0);
                else
                    return;

                SaveSettings();
            };

            card.Controls.Add(f);

            card.TextWidth = Math.Max(80, f.Left - 14 - 12);

            return f.Box;
        }

        private T AddPage<T>(int page, T c) where T : Control
        {
            c.Text = TText(c.Text);
            if (c is BindTile bind)
            {
                bind.Title = TText(bind.Title);
                bind.PrimaryLabel = TText(bind.PrimaryLabel);
                bind.SecondaryLabel = TText(bind.SecondaryLabel);
            }
            if (c is CheckRow check)
            {
                check.Title = TText(check.Title);
                check.Sub = TText(check.Sub);
            }
            settingsModal.Controls.Add(c);
            tabPages[page].Add(c);
            return c;
        }

        private string TText(string text)
        {
            if (string.IsNullOrEmpty(text))
                return text;

            const string englishFpsPrefix = "Confirm delay: ";
            const string portugueseFpsPrefix = "Atraso da confirmação: ";
            if (language == "pt" && text.StartsWith(englishFpsPrefix, StringComparison.Ordinal))
                return portugueseFpsPrefix + text.Substring(englishFpsPrefix.Length);
            if (language != "pt" && text.StartsWith(portugueseFpsPrefix, StringComparison.Ordinal))
                return englishFpsPrefix + text.Substring(portugueseFpsPrefix.Length);

            if (language == "pt")
            {
                switch (text)
                {
                    case "Keybinds": return "Teclas";
                    case "Performance": return "Desempenho";
                    case "Misc": return "Geral";
                    case "LANGUAGE": return "IDIOMA";
                    case "English": return "Inglês";
                    case "Português": return "Português";
                    case "Light": return "Claro";
                    case "Black": return "Preto";
                    case "Light Glass": return "Vidro claro";
                    case "Dark Glass": return "Vidro escuro";
                    case "Configure your in-game building and movement keys": return "Configure as teclas de construção e movimento do jogo.";
                    case "Place Build is shared by all build options.": return "A tecla de construção é compartilhada por todas as opções.";
                    case "Sprint for Building": return "Sprint ao construir";
                    case "Taps Sprint after a build action.": return "Toca o Sprint após uma ação de construção.";
                    case "Taps Sprint after a build action": return "Toca o Sprint após uma ação de construção";
                    case "Select or place a build  →  tap Sprint": return "Seleciona ou coloca uma construção  →  toca o Sprint";
                    case "Close macro when Fortnite closes": return "Fechar o macro ao fechar o Fortnite";
                    case "Closes the macro after Fortnite exits.": return "Fecha o macro quando o Fortnite for encerrado.";
                    case "Each feature has one action key and one on/off toggle key.": return "Cada recurso tem uma tecla de ação e uma tecla para ligar/desligar.";
                    case "Set your in-game FPS to calculate the shortest reliable confirm delay.": return "Ajuste o FPS para calcular o menor atraso confiável da confirmação.";
                    case "Reads mouse buttons through Raw Input (no mouse hook), so aim stays smooth.": return "Lê os botões do mouse pelo Raw Input para manter a mira suave.";
                    case "Keeps the macro warm for 2 s after each use (lower latency, low CPU).": return "Mantém o macro preparado por 2 s após o uso, com menor latência.";
                    case "Closes the macro completely": return "Fecha o macro completamente";
                    case "Reset pop-up layout": return "Restaurar layout dos pop-ups";
                    case "Restores popup positions and states to their defaults": return "Restaura as posições e o estado padrão dos pop-ups";
                    case "OPTIONS": return "OPÇÕES";
                    case "Maximum of 3 custom tabs.": return "Máximo de 3 abas personalizadas.";
                    case "Custom": return "Personalizada";
                    case "EDIT BINDS": return "TECLAS DE EDIÇÃO";
                    case "BUILD BINDS": return "TECLAS DE CONSTRUÇÃO";
                    case "MOVEMENT & TOGGLES": return "MOVIMENTO E ALTERNÂNCIA";
                    case "Edit": return "Editar";
                    case "Confirm Edit": return "Confirmar edição";
                    case "Single Edit": return "Edição simples";
                    case "Double Edit": return "Edição dupla";
                    case "Wall": return "Parede";
                    case "Floor": return "Chão";
                    case "Stair": return "Rampa";
                    case "Cone": return "Cone";
                    case "Place Build": return "Colocar construção";
                    case "Walk Key": return "Tecla de andar";
                    case "Sprint": return "Corrida";
                    case "Pump Pullout": return "Puxar ao editar";
                    case "EDIT KEY HOLD": return "DURAÇÃO DA TECLA DE EDIÇÃO";
                    case "Set your in-game FPS to match your game settings.": return "Ajuste o FPS para corresponder às configurações do jogo.";
                    case "ADVANCED": return "AVANÇADO";
                    case "Crosshair Placement Precision": return "Precisão ao posicionar construções";
                    case "Reads mouse buttons through Raw Input for more reliable placement.": return "Lê os botões do mouse via Raw Input para posicionar com mais precisão.";
                    case "Rapid Trigger": return "Gatilho rápido";
                    case "Keeps the sender thread active while a macro is enabled.": return "Mantém o envio ativo enquanto um macro estiver ligado.";
                    case "MENU": return "MENU";
                    case "Rebind the menu toggle or set a panic key to kill all macros. Mouse buttons are not allowed here.": return "Configure a tecla do menu ou uma tecla de emergência. Botões do mouse não são permitidos aqui.";
                    case "Menu Toggle": return "Abrir/fechar menu";
                    case "Kill Switch": return "Desativar macros";
                    case "Visibility Toggle Key": return "Alternar visibilidade";
                    case "THEME": return "TEMA";
                    case "Appearance": return "Aparência";
                    case "WINDOW": return "JANELA";
                    case "Hide from taskbar and tray": return "Ocultar da barra e bandeja";
                    case "Hides both icons. Use the Visibility Toggle Key to show them again.": return "Oculta os dois ícones. Use a tecla de visibilidade para exibi-los novamente.";
                    case "Only in Fortnite": return "Somente no Fortnite";
                    case "Macros only fire while Fortnite is the focused window.": return "Os macros só funcionam quando o Fortnite está em foco.";
                    case "EXIT MACRO": return "FECHAR MACRO";
                    case "Key": return "Tecla";
                    case "Toggle": return "Alternar";
                    case "New Tab": return "Nova aba";
                    case "Settings": return "Configurações";
                    case "Editing": return "Edição";
                    case "Building": return "Construção";
                    case "Movement": return "Movimento";
                    case "Utility": return "Utilidades";
                    case "Drag Edit": return "Edição arrastando";
                    case "Walk Build": return "Construir andando";
                    case "Ghost Bind": return "Ghost Bind";
                    case "Holds Confirm Edit while the edit key is held": return "Mantém Confirmar edição pressionada enquanto a tecla de edição estiver pressionada";
                    case "One tap: presses Edit and Confirm Edit once (set the trigger key)": return "Um toque: pressiona Editar e Confirmar edição uma vez (configure a tecla de ativação)";
                    case "Auto-click: keeps tapping Edit and Confirm Edit while the trigger key is held": return "Repete Editar e Confirmar edição enquanto a tecla de ativação estiver pressionada";
                    case "Sends the shared Place Build key with the selected building piece": return "Envia a tecla de construção junto com a peça selecionada";
                    case "Builds while walking (uses the Place Build key; the walk key is in Settings > Keybinds)": return "Constrói enquanto anda (a tecla de andar fica em Configurações > Teclas)";
                    case "Keeps pressing the Place Build key until you turn it off": return "Mantém a tecla de construção pressionada até você desligar";
                    case "Reactivates Sprint when movement resumes, including after building": return "Reativa o Sprint ao voltar a se mover, inclusive após construir";
                    case "Switches to your weapon or pickaxe after the edit ends": return "Puxa sua arma ou picareta ao terminar a edição";
                    case "Click: change key  |  Right click: remove": return "Clique: alterar tecla | Clique direito: remover";
                    case "Shared Place Build key  |  Click: change  |  Right click: remove": return "Tecla de construção compartilhada | Clique: alterar | Clique direito: remover";
                    case "Show / hide": return "Mostrar/ocultar";
                    case "Exit": return "Sair";
                    case "Click the left key to bind the feature; click Toggle to bind its on/off key. Right-click a key to clear it.": return "Clique na tecla à esquerda para configurar; clique em Alternar para configurar liga/desliga. Clique direito para limpar.";
                    case "Delay": return "Atraso";
                    case "Wait in milliseconds": return "Espera em milissegundos";
                    case "How it works": return "Como funciona";
                    case "Select at least one option.": return "Selecione pelo menos uma opção.";
                    case "Tab name": return "Nome da aba";
                    case "CREATE TAB": return "CRIAR ABA";
                    case "Click: open / collapse  |  Right click: delete tab": return "Clique: abrir/recolher | Clique direito: excluir aba";
                    case "Click: open / collapse": return "Clique: abrir/recolher";
                    case "opens / closes menu": return "abre/fecha o menu";
                    case "Move tabs together": return "Mover abas juntas";
                    case "Drag the menu to move all tabs": return "Arraste o menu para mover todas as abas";
                    case "Reset Build on Scroll": return "Resetar build no scroll";
                    case "Reset Build": return "Resetar build";
                    case "Taps Edit, then the Reset Build key, on each scroll in the chosen direction": return "Toca Editar e depois a tecla de resetar build a cada scroll na direção escolhida";
                    case "Taps Edit, then Reset Build, on each scroll.": return "Toca Editar e depois Resetar build a cada scroll.";
                    case "Scroll direction": return "Direção do scroll";
                    case "Which way triggers the reset": return "Qual direção ativa o reset";
                    case "Scroll Down": return "Scroll para baixo";
                    case "Scroll Up": return "Scroll para cima";
                    default: return text;
                }
            }

            switch (text)
            {
                case "Teclas": return "Keybinds";
                case "Desempenho": return "Performance";
                case "Geral": return "Misc";
                case "IDIOMA": return "LANGUAGE";
                case "Inglês": return "English";
                case "Claro": return "Light";
                case "Preto": return "Black";
                case "Vidro claro": return "Light Glass";
                case "Vidro escuro": return "Dark Glass";
                case "Configure as teclas de construção e movimento do jogo.": return "Configure your in-game building and movement keys";
                case "A tecla de construção é compartilhada por todas as opções.": return "Place Build is shared by all build options.";
                case "Cada recurso tem uma tecla de ação e uma tecla para ligar/desligar.": return "Each feature has one action key and one on/off toggle key.";
                case "Ajuste o FPS para calcular o menor atraso confiável da confirmação.": return "Set your in-game FPS to calculate the shortest reliable confirm delay.";
                case "Lê os botões do mouse pelo Raw Input para manter a mira suave.": return "Reads mouse buttons through Raw Input (no mouse hook), so aim stays smooth.";
                case "Mantém o macro preparado por 2 s após o uso, com menor latência.": return "Keeps the macro warm for 2 s after each use (lower latency, low CPU).";
                case "Fecha o macro completamente": return "Closes the macro completely";
                case "Restaurar layout dos pop-ups": return "Reset pop-up layout";
                case "Restaura as posições e o estado padrão dos pop-ups": return "Restores popup positions and states to their defaults";
                case "OPÇÕES": return "OPTIONS";
                case "Máximo de 3 abas personalizadas.": return "Maximum of 3 custom tabs.";
                case "Personalizada": return "Custom";
                case "TECLAS DE EDIÇÃO": return "EDIT BINDS";
                case "TECLAS DE CONSTRUÇÃO": return "BUILD BINDS";
                case "MOVIMENTO E ALTERNÂNCIA": return "MOVEMENT & TOGGLES";
                case "Editar": return "Edit";
                case "Confirmar edição": return "Confirm Edit";
                case "Edição simples": return "Single Edit";
                case "Edição dupla": return "Double Edit";
                case "Parede": return "Wall";
                case "Chão": return "Floor";
                case "Rampa": return "Stair";
                case "Colocar construção": return "Place Build";
                case "Sprint ao construir": return "Sprint for Building";
                case "Toca o Sprint após uma ação de construção.": return "Taps Sprint after a build action.";
                case "Toca o Sprint após uma ação de construção": return "Taps Sprint after a build action";
                case "Seleciona ou coloca uma construção  →  toca o Sprint": return "Select or place a build  →  tap Sprint";
                case "Fechar o macro ao fechar o Fortnite": return "Close macro when Fortnite closes";
                case "Fecha o macro quando o Fortnite for encerrado.": return "Closes the macro after Fortnite exits.";
                case "Tecla de andar": return "Walk Key";
                case "Corrida": return "Sprint";
                case "Puxar ao editar": return "Pump Pullout";
                case "DURAÇÃO DA TECLA DE EDIÇÃO": return "EDIT KEY HOLD";
                case "Ajuste o FPS para corresponder às configurações do jogo.": return "Set your in-game FPS to match your game settings.";
                case "AVANÇADO": return "ADVANCED";
                case "Precisão ao posicionar construções": return "Crosshair Placement Precision";
                case "Lê os botões do mouse via Raw Input para posicionar com mais precisão.": return "Reads mouse buttons through Raw Input for more reliable placement.";
                case "Gatilho rápido": return "Rapid Trigger";
                case "Mantém o envio ativo enquanto um macro estiver ligado.": return "Keeps the sender thread active while a macro is enabled.";
                case "Configure a tecla do menu ou uma tecla de emergência. Botões do mouse não são permitidos aqui.": return "Rebind the menu toggle or set a panic key to kill all macros. Mouse buttons are not allowed here.";
                case "Abrir/fechar menu": return "Menu Toggle";
                case "Desativar macros": return "Kill Switch";
                case "Alternar visibilidade": return "Visibility Toggle Key";
                case "TEMA": return "THEME";
                case "Aparência": return "Appearance";
                case "JANELA": return "WINDOW";
                case "Ocultar da barra e bandeja": return "Hide from taskbar and tray";
                case "Oculta os dois ícones. Use a tecla de visibilidade para exibi-los novamente.": return "Hides both icons. Use the Visibility Toggle Key to show them again.";
                case "Somente no Fortnite": return "Only in Fortnite";
                case "Os macros só funcionam quando o Fortnite está em foco.": return "Macros only fire while Fortnite is the focused window.";
                case "FECHAR MACRO": return "EXIT MACRO";
                case "Tecla": return "Key";
                case "Alternar": return "Toggle";
                case "Nova aba": return "New Tab";
                case "Configurações": return "Settings";
                case "Edição": return "Editing";
                case "Construção": return "Building";
                case "Movimento": return "Movement";
                case "Utilidades": return "Utility";
                case "Edição arrastando": return "Drag Edit";
                case "Construir andando": return "Walk Build";
                case "Mantém Confirmar edição pressionada enquanto a tecla de edição estiver pressionada": return "Holds Confirm Edit while the edit key is held";
                case "Um toque: pressiona Editar e Confirmar edição uma vez (configure a tecla de ativação)": return "One tap: presses Edit and Confirm Edit once (set the trigger key)";
                case "Repete Editar e Confirmar edição enquanto a tecla de ativação estiver pressionada": return "Auto-click: keeps tapping Edit and Confirm Edit while the trigger key is held";
                case "Envia a tecla de construção junto com a peça selecionada": return "Sends the shared Place Build key with the selected building piece";
                case "Constrói enquanto anda (a tecla de andar fica em Configurações > Teclas)": return "Builds while walking (uses the Place Build key; the walk key is in Settings > Keybinds)";
                case "Mantém a tecla de construção pressionada até você desligar": return "Keeps pressing the Place Build key until you turn it off";
                case "Reativa o Sprint ao voltar a se mover, inclusive após construir": return "Reactivates Sprint when movement resumes, including after building";
                case "Puxa sua arma ou picareta ao terminar a edição": return "Switches to your weapon or pickaxe after the edit ends";
                case "Clique: alterar tecla | Clique direito: remover": return "Click: change key  |  Right click: remove";
                case "Tecla de construção compartilhada | Clique: alterar | Clique direito: remover": return "Shared Place Build key  |  Click: change  |  Right click: remove";
                case "Mostrar/ocultar": return "Show / hide";
                case "Sair": return "Exit";
                case "Clique na tecla à esquerda para configurar; clique em Alternar para configurar liga/desliga. Clique direito para limpar.": return "Click the left key to bind the feature; click Toggle to bind its on/off key. Right-click a key to clear it.";
                case "Atraso": return "Delay";
                case "Espera em milissegundos": return "Wait in milliseconds";
                case "Como funciona": return "How it works";
                case "Selecione pelo menos uma opção.": return "Select at least one option.";
                case "Nome da aba": return "Tab name";
                case "CRIAR ABA": return "CREATE TAB";
                case "Clique: abrir/recolher | Clique direito: excluir aba": return "Click: open / collapse  |  Right click: delete tab";
                case "Clique: abrir/recolher": return "Click: open / collapse";
                case "abre/fecha o menu": return "opens / closes menu";
                case "Mover abas juntas": return "Move tabs together";
                case "Arraste o menu para mover todas as abas": return "Drag the menu to move all tabs";
                case "Resetar build no scroll": return "Reset Build on Scroll";
                case "Resetar build": return "Reset Build";
                case "Toca Editar e depois a tecla de resetar build a cada scroll na direção escolhida": return "Taps Edit, then the Reset Build key, on each scroll in the chosen direction";
                case "Toca Editar e depois Resetar build a cada scroll.": return "Taps Edit, then Reset Build, on each scroll.";
                case "Direção do scroll": return "Scroll direction";
                case "Qual direção ativa o reset": return "Which way triggers the reset";
                case "Scroll para baixo": return "Scroll Down";
                case "Scroll para cima": return "Scroll Up";
                default: return text;
            }
        }

        private void ChangeLanguage(string selectedLanguage)
        {
            language = selectedLanguage == "pt" ? "pt" : "en";
            if (languageBar != null)
                languageBar.Selected = language == "pt" ? 1 : 0;

            ApplyLanguageToUi();
            SaveSettings();
        }

        private void ApplyLanguageToUi()
        {
            TranslateControlTree(this);

            foreach (PopupCard popup in popups)
            {
                popup.Language = language;
                TranslateControlTree(popup);
                popup.Invalidate();
            }

            foreach (TabInfo tab in tabs)
            {
                if (!tab.Custom)
                    tab.Title = TText(tab.Title);

                TranslateControlTree(tab.Panel);
                if (tab.Custom)
                {
                    tab.Nav.Text = tab.Title;
                    tab.Panel.Title = tab.Title;
                }
                tab.Panel.Invalidate();
            }

            if (languageBar != null)
                languageBar.Items = new[] { TText("English"), TText("Português") };
            if (tabTheme != null)
                tabTheme.Items = new[] { TText("Light"), TText("Black"), TText("Light Glass"), TText("Dark Glass") };
            if (settingsTabs != null)
                settingsTabs.Items = new[] { TText("Keybinds"), TText("Performance"), TText("Misc") };

            if (trayMenu != null)
                foreach (ToolStripItem item in trayMenu.Items)
                    item.Text = TText(item.Text ?? string.Empty);

            UpdateMenuHint();
            Invalidate(true);
        }

        private void TranslateControlTree(Control root)
        {
            root.Text = TText(root.Text);

            if (root is PopupCard popup)
            {
                popup.Title = TText(popup.Title);
                popup.Language = language;
            }
            if (root is BindTile bind)
            {
                bind.Title = TText(bind.Title);
                bind.PrimaryLabel = TText(bind.PrimaryLabel);
                bind.SecondaryLabel = TText(bind.SecondaryLabel);
            }
            if (root is CheckRow check)
            {
                check.Title = TText(check.Title);
                check.Sub = TText(check.Sub);
            }
            if (root is RowCard row)
            {
                row.Title = TText(row.Title);
                row.Subtitle = TText(row.Subtitle);
            }
            if (root is FeatureRow featureRow)
                featureRow.Title = TText(featureRow.Title);
            if (root is PanelCard panel)
                panel.Title = TText(panel.Title);
            if (root is TabBar bar)
            {
                for (int i = 0; i < bar.Items.Length; i++)
                    bar.Items[i] = TText(bar.Items[i]);
            }

            string? tooltip = tips.GetToolTip(root);
            if (!string.IsNullOrEmpty(tooltip))
                tips.SetToolTip(root, TText(tooltip));

            foreach (Control child in root.Controls)
                TranslateControlTree(child);
            root.Invalidate();
        }

        private void AddSection(int page, string text, int y)
        {
            AddPage(page, new SectionTitle
            {
                Text = text,
                Bounds = new Rectangle(20, y, MW - 40, 18)
            });
        }

        private void AddNote(int page, string text, int y, int tone)
        {
            AddPage(page, new TextLabel
            {
                Text = text,
                Font = Ui.FSub,
                Tone = tone,
                Bounds = new Rectangle(20, y, MW - 40, 18)
            });
        }

        private void AddTile(int page, int x, int y, int w, string title,
            Func<Keys> key, Func<bool> waiting, Action change, Action clear)
        {
            BindTile t = new BindTile
            {
                Title = TText(title),
                Bounds = new Rectangle(x, y, w, 34)
            };

            t.Change += change;
            t.Clear += clear;

            tips.SetToolTip(t, TText("Click: change key  |  Right click: remove"));

            AddPage(page, t);

            tiles.Add(new TileRef { Tile = t, Key = key, Waiting = waiting });
        }

        private void AddDualTile(int page, int x, int y, int w, string title,
            Func<Keys> key, Func<bool> waiting, Action change, Action clear,
            Func<Keys> toggleKey, Func<bool> toggleWaiting, Action toggleChange, Action toggleClear)
        {
            BindTile t = new BindTile
            {
                Title = title,
                HasSecondary = true,
                Bounds = new Rectangle(x, y, w, 44)
            };

            t.Change += change;
            t.Clear += clear;
            t.SecondaryChange += toggleChange;
            t.SecondaryClear += toggleClear;
            tips.SetToolTip(t, TText("Click the left key to bind the feature; click Toggle to bind its on/off key. Right-click a key to clear it."));
            AddPage(page, t);
            tiles.Add(new TileRef
            {
                Tile = t,
                Key = key,
                Waiting = waiting,
                SecondaryKey = toggleKey,
                SecondaryWaiting = toggleWaiting
            });
        }

        private void ShowSettingsTab(int i)
        {
            for (int p = 0; p < tabPages.Length; p++)
            {
                foreach (Control c in tabPages[p])
                    c.Visible = p == i;
            }

            if (settingsTabs.Selected != i)
                settingsTabs.Selected = i;
        }

        private void ShowSettings(int tab)
        {
            bool open = settingsModal.Visible && openPopup == settingsModal;

            if (open && settingsTabs.Selected == tab)
            {
                HidePopups();
                return;
            }

            ShowSettingsTab(tab);

            if (!open)
            {
                HidePopups();

                if (!settingsModal.HasSavedLocation)
                {
                    Point settingsPoint = PointToScreen(new Point((WinW - MW) / 2, 18));
                    Rectangle desktop = SystemInformation.VirtualScreen;
                    settingsModal.Location = new Point(
                        Math.Max(desktop.Left, Math.Min(settingsPoint.X, desktop.Right - settingsModal.Width)),
                        Math.Max(desktop.Top, Math.Min(settingsPoint.Y, desktop.Bottom - settingsModal.Height)));
                    settingsModal.HasSavedLocation = true;
                }
                settingsModal.AnimateShow(this);
                settingsModal.BringToFront();

                openPopup = settingsModal;
                SaveSettings();
            }
        }

        private void BuildSettingsModal()
        {
            DragMacro d = drags[0];
            AutoEdit single = autos[0];
            AutoEdit dbl = autos[1];
            PostAction pump = extras[0];
            PostAction sprint = extras[1];

            settingsModal = NewPopup("Settings");
            settingsModal.Glyph = "≡";
            settingsModal.ShowFooter = true;
            settingsModal.Size = new Size(MW, MH);

            settingsTabs = new TabBar
            {
                Items = new[] { TText("Keybinds"), TText("Performance"), TText("Misc") },
                Bounds = new Rectangle(20, 54, MW - 40, 34)
            };

            settingsTabs.Changed += i => ShowSettingsTab(i);
            settingsModal.Controls.Add(settingsTabs);

            int cx = 20;
            int cw = MW - 40;
            int half = (cw - 10) / 2;
            int x2 = cx + half + 10;
            AddNote(0, "Configure your in-game building and movement keys", 98, 2);

            AddSection(0, "EDIT BINDS", 124);
            AddTile(0, cx, 148, half, "Edit", () => d.ActionKey, () => d.Cap == 0,
                () => StartDragCapture(d, 0), () => ClearDragKey(d, 0));
            AddTile(0, x2, 148, half, "Confirm Edit", () => d.ConfirmKey, () => d.Cap == 1,
                () => StartDragCapture(d, 1), () => ClearDragKey(d, 1));
            AddTile(0, cx, 188, half, "Single Edit", () => single.TriggerKey, () => single.Capturing,
                () => StartAutoCapture(single), () => ClearAutoKey(single));
            AddTile(0, x2, 188, half, "Double Edit", () => dbl.TriggerKey, () => dbl.Capturing,
                () => StartAutoCapture(dbl), () => ClearAutoKey(dbl));

            AddSection(0, "BUILD BINDS", 234);
            AddTile(0, cx, 258, half, "Wall", () => build.PieceKeys[0], () => build.CapturingTarget == 0,
                () => StartBuildCapture(0), () => ClearBuildPiece(0));
            AddTile(0, x2, 258, half, "Floor", () => build.PieceKeys[3], () => build.CapturingTarget == 3,
                () => StartBuildCapture(3), () => ClearBuildPiece(3));
            AddTile(0, cx, 298, half, "Stair", () => build.PieceKeys[1], () => build.CapturingTarget == 1,
                () => StartBuildCapture(1), () => ClearBuildPiece(1));
            AddTile(0, x2, 298, half, "Cone", () => build.PieceKeys[2], () => build.CapturingTarget == 2,
                () => StartBuildCapture(2), () => ClearBuildPiece(2));
            AddTile(0, cx, 338, half, "Place Build", () => build.BuildKey,
                () => build.CapturingTarget == BuildMacro.TargetBuildKey,
                () => StartBuildCapture(BuildMacro.TargetBuildKey), () => ClearBuildKey());
            AddTile(0, x2, 338, half, "Walk Key", () => build.WalkKey,
                () => build.CapturingTarget == BuildMacro.TargetWalkKey,
                () => StartBuildCapture(BuildMacro.TargetWalkKey), () => ClearBuildWalkKey());
            AddTile(0, cx, 378, half, "Reset Build", () => resetScrollKey, () => capturingResetScroll,
                () => StartResetScrollCapture(), () => ClearResetScrollKey());
            AddPage(0, new TextLabel
            {
                Text = "Place Build is shared by all build options.",
                Font = Ui.FSub,
                Tone = 2,
                Bounds = new Rectangle(x2 + 4, 387, half, 18)
            });

            AddSection(0, "MOVEMENT & TOGGLES", 426);
            AddNote(0, "Each feature has one action key and one on/off toggle key.", 450, 2);
            AddDualTile(0, cx, 474, half, "Sprint for Building",
                () => sprint.Key, () => sprint.CapturingKey,
                () => StartExtraCapture(sprint, true), () => ClearExtraKey(sprint),
                () => sprint.ToggleKey, () => sprint.CapturingToggle,
                () => StartExtraCapture(sprint, false), () => ClearExtraToggle(sprint));
            AddDualTile(0, x2, 474, half, "Pump Pullout",
                () => pump.Key, () => pump.CapturingKey,
                () => StartExtraCapture(pump, true), () => ClearExtraKey(pump),
                () => pump.ToggleKey, () => pump.CapturingToggle,
                () => StartExtraCapture(pump, false), () => ClearExtraToggle(pump));
            AddSection(1, "EDIT KEY HOLD", 98);
            AddNote(1, "Set your in-game FPS to calculate the shortest reliable confirm delay.", 122, 2);

            FpsPicker pick = AddPage(1, new FpsPicker
            {
                Bounds = new Rectangle(cx, 148, cw, 38)
            });

            pick.Changed += fps => SetTargetFps(fps);
            d.SegFps = pick;

            lblFpsInfo = AddPage(1, new TextLabel
            {
                Text = "",
                Font = Ui.FSub,
                Tone = 1,
                Bounds = new Rectangle(cx, 194, cw, 18)
            });

            AddSection(1, "ADVANCED", 232);

            chkPrecision = AddPage(1, new CheckRow
            {
                Title = "Crosshair Placement Precision",
                Sub = "Reads mouse buttons through Raw Input (no mouse hook), so aim stays smooth.",
                Bounds = new Rectangle(cx, 258, cw, 44)
            });

            chkPrecision.Toggled += on =>
            {
                useRawMouse = on;
                SaveSettings();
                RefreshMouseHook();
            };

            chkRapid = AddPage(1, new CheckRow
            {
                Title = "Rapid Trigger",
                Sub = "Keeps the macro warm for 2 s after each use (lower latency, low CPU).",
                Bounds = new Rectangle(cx, 308, cw, 44)
            });

            chkRapid.Toggled += on =>
            {
                hotWhileActive = on;
                SaveSettings();
                RefreshMouseHook();
            };
            AddSection(2, "MENU", 98);
            AddNote(2, "Rebind the menu toggle or set a panic key to kill all macros. Mouse buttons are not allowed here.", 122, 2);

            AddTile(2, cx, 148, cw, "Menu Toggle", () => menuKey, () => capturingMenu,
                () => StartMenuCapture(), () => { });
            AddTile(2, cx, 188, cw, "Kill Switch", () => killKey, () => capturingKill,
                () => StartKillCapture(), () => ClearKillKey());
            AddTile(2, cx, 228, cw, "Visibility Toggle Key", () => hideKey, () => capturingHide,
                () => StartHideCapture(), () => ClearHideKey());

            AddSection(2, "THEME", 278);

            AddPage(2, new TextLabel
            {
                Text = "Appearance",
                Font = Ui.FRow,
                Tone = 0,
                Bounds = new Rectangle(cx, 302, 200, 18)
            });

            tabTheme = AddPage(2, new TabBar
            {
                Items = new[] { TText("Light"), TText("Black"), TText("Light Glass"), TText("Dark Glass") },
                Bounds = new Rectangle(cx, 324, cw, 32)
            });

            tabTheme.Changed += SetThemeMode;

            AddSection(2, "LANGUAGE", 374);

            languageBar = AddPage(2, new TabBar
            {
                Items = new[] { TText("English"), TText("Português") },
                Selected = language == "pt" ? 1 : 0,
                Bounds = new Rectangle(cx, 398, cw, 34)
            });
            languageBar.Changed += i => ChangeLanguage(i == 1 ? "pt" : "en");

            AddSection(2, "WINDOW", 442);

            chkHide = AddPage(2, new CheckRow
            {
                Title = "Hide from taskbar and tray",
                Sub = "Hides both icons. Use the Visibility Toggle Key to show them again.",
                Bounds = new Rectangle(cx, 466, cw, 44)
            });

            chkHide.Toggled += on =>
            {
                hideFromTaskbar = on;
                ApplyTaskbarVisibility();
                SaveSettings();
            };

            chkOnly = AddPage(2, new CheckRow
            {
                Title = "Only in Fortnite",
                Sub = "Macros only fire while Fortnite is the focused window.",
                Bounds = new Rectangle(cx, 514, cw, 44)
            });

            chkOnly.Toggled += on =>
            {
                onlyInFortnite = on;
                SaveSettings();
            };

            chkCloseWithFortnite = AddPage(2, new CheckRow
            {
                Title = "Close macro when Fortnite closes",
                Sub = "Closes the macro after Fortnite exits.",
                Bounds = new Rectangle(cx, 562, cw, 44)
            });

            chkCloseWithFortnite.Toggled += on =>
            {
                closeWhenFortniteCloses = on;
                SaveSettings();
                UpdateFortniteMonitor();
            };

            GlassButton exit = AddPage(2, new GlassButton
            {
                Text = "EXIT MACRO",
                Bounds = new Rectangle(cx + cw - 150, 612, 150, 34)
            });

            exit.Click += (s, e) => Close();
            tips.SetToolTip(exit, TText("Closes the macro completely"));

            GlassButton resetLayout = AddPage(2, new GlassButton
            {
                Text = TText("Reset pop-up layout"),
                Bounds = new Rectangle(cx, 612, cw - 160, 34)
            });
            resetLayout.Click += (s, e) => ResetPopupLayout();
            tips.SetToolTip(resetLayout, TText("Restores popup positions and states to their defaults"));

            ShowSettingsTab(0);
        }

        private static Point ClampToVirtualScreen(Point location, int width, int height)
        {
            Rectangle desktop = SystemInformation.VirtualScreen;
            int maxX = Math.Max(desktop.Left, desktop.Right - width);
            int maxY = Math.Max(desktop.Top, desktop.Bottom - height);
            return new Point(
                Math.Max(desktop.Left, Math.Min(location.X, maxX)),
                Math.Max(desktop.Top, Math.Min(location.Y, maxY)));
        }

        private void ResetPopupLayout()
        {
            HidePopups();
            savedPopupPositions.Clear();
            Point home = ClampToVirtualScreen(DefaultMainHome(), WinW, WinH);
            fxHome = home;
            syncingTabsToMain = true;
            try { Location = home; }
            finally { syncingTabsToMain = false; }
            previousMainLocation = home;

            int customIndex = 0;
            foreach (TabInfo tab in tabs)
            {
                tab.Closed = false;
                tab.Panel.SetCollapsed(false);
                Point offset = tab.Custom ? DefaultCustomPos(customIndex++) :
                    (tab.Id == "editing" ? DefaultBuiltInPos(0) :
                     tab.Id == "building" ? DefaultBuiltInPos(1) :
                     tab.Id == "movement" ? DefaultBuiltInPos(2) : DefaultBuiltInPos(3));
                Point target = ClampToVirtualScreen(
                    new Point(StableMainLocation.X + offset.X, StableMainLocation.Y + offset.Y),
                    PanW, Math.Max(PanelCard.HeaderH + 4, tab.Panel.Height));

                tab.Panel.SetStableLocation(target);
                if (!tab.Panel.Visible)
                    tab.Panel.AnimateShow(this);
            }

            foreach (PopupCard popup in popups)
                popup.HasSavedLocation = false;
            Point settingsPoint = new Point(home.X + (WinW - MW) / 2, home.Y + 18);
            settingsModal.SetStableLocation(ClampToVirtualScreen(settingsPoint, settingsModal.Width, settingsModal.Height));
            settingsModal.HasSavedLocation = true;
            settingsModal.AnimateShow(this);
            settingsModal.BringToFront();
            openPopup = settingsModal;

            SaveSettings();
        }

        private void ThemeFields(Control parent)
        {
            foreach (Control c in parent.Controls)
            {
                Field? f = c as Field;

                if (f != null)
                {
                    f.Box.BackColor = Ui.Card;
                    f.Box.ForeColor = Ui.Fg;
                }

                if (c.HasChildren)
                    ThemeFields(c);
            }
        }

        private void SetThemeMode(int mode)
        {
            themeMode = Math.Max(0, Math.Min(3, mode));

            Ui.SetTheme(themeMode);
            ThemeFields(this);
            Invalidate(true);
            foreach (TabInfo tab in tabs)
            {
                ThemeFields(tab.Panel);
                tab.Panel.Invalidate(true);
                if (tab.Panel.Visible)
                    tab.Panel.Update();
            }

            foreach (PopupCard popup in popups)
            {
                ThemeFields(popup);
                popup.Invalidate(true);
                if (popup.Visible)
                    popup.Update();
            }

            Update();

            SaveSettings();
        }
        private void ApplyTaskbarVisibility()
        {
            try
            {
                if (IsHandleCreated)
                {
                    int ex = GetWindowLong(Handle, -20);

                    if (hideFromTaskbar)
                    {
                        ex |= 0x80;
                        ex &= ~0x40000;
                    }
                    else
                    {
                        ex &= ~0x80;
                        ex |= 0x40000;
                    }

                    SetWindowLong(Handle, -20, ex);
                    SetWindowPos(Handle, IntPtr.Zero, 0, 0, 0, 0, 0x0037);
                }

                if (tray != null)
                    tray.Visible = !hideFromTaskbar;
            }
            catch
            {
            }
        }

        private void ToggleTaskbarVisibility()
        {
            hideFromTaskbar = !hideFromTaskbar;

            ApplyTaskbarVisibility();
            SaveSettings();
            UpdateAllStatus();
        }

        private void BuildFeatures()
        {
            DragMacro d = drags[0];
            AutoEdit single = autos[0];
            AutoEdit dbl = autos[1];
            PostAction pump = extras[0];
            PostAction sprint = extras[1];

            features.Add(new Feature
            {
                Id = "drag",
                Title = "Drag Edit",
                Help = "Holds Confirm Edit while the edit key is held",
                Enabled = () => d.Enabled,
                SetEnabled = on => SetMacroEnabled(d, on),
                Key = () => d.ActionKey,
                Waiting = () => d.Cap == 0,
                Change = () => StartDragCapture(d, 0),
                Clear = () => ClearDragKey(d, 0),
                Dots = p => ShowSettings(1)
            });

            features.Add(new Feature
            {
                Id = "single",
                Title = "Single Edit",
                Help = "One tap: presses Edit and Confirm Edit once (set the trigger key)",
                Enabled = () => single.Enabled,
                SetEnabled = on => SetAutoEnabled(single, on),
                Key = () => single.TriggerKey,
                Waiting = () => single.Capturing,
                Change = () => StartAutoCapture(single),
                Clear = () => ClearAutoKey(single),
                Dots = p => ShowSettings(1)
            });

            features.Add(new Feature
            {
                Id = "double",
                Title = "Double Edit",
                Help = "Auto-click: keeps tapping Edit and Confirm Edit while the trigger key is held",
                Enabled = () => dbl.Enabled,
                SetEnabled = on => SetAutoEnabled(dbl, on),
                Key = () => dbl.TriggerKey,
                Waiting = () => dbl.Capturing,
                Change = () => StartAutoCapture(dbl),
                Clear = () => ClearAutoKey(dbl),
                Dots = p => ShowSettings(1)
            });

            features.Add(new Feature
            {
                Id = "build",
                Title = "Place Build",
                Help = "Sends the shared Place Build key with the selected building piece",
                ChipTip = PlaceTip,
                Enabled = () => build.Enabled,
                SetEnabled = on => SetBuildEnabled(on),
                Key = () => build.BuildKey,
                Waiting = () => build.CapturingTarget == BuildMacro.TargetBuildKey,
                Change = () => StartBuildCapture(BuildMacro.TargetBuildKey),
                Clear = () => ClearBuildKey(),
                Dots = p => TogglePopup(popupBuild, p.Left, p.Bottom + 8)
            });

            features.Add(new Feature
            {
                Id = "walk",
                Title = "Walk Build",
                Help = "Builds while walking (uses the Place Build key; the walk key is in Settings > Keybinds)",
                ChipTip = PlaceTip,
                Enabled = () => build.WalkEnabled,
                SetEnabled = on => SetWalkEnabled(on),
                Key = () => build.BuildKey,
                Waiting = () => build.CapturingTarget == BuildMacro.TargetBuildKey,
                Change = () => StartBuildCapture(BuildMacro.TargetBuildKey),
                Clear = () => ClearBuildKey(),
                Dots = p => TogglePopup(popupBuild, p.Left, p.Bottom + 8)
            });

            features.Add(new Feature
            {
                Id = "ghost",
                Title = "Ghost Bind",
                Help = "Keeps pressing the Place Build key until you turn it off",
                ChipTip = PlaceTip,
                Enabled = () => ghostEnabled,
                SetEnabled = on => SetGhostEnabled(on),
                Key = () => build.BuildKey,
                Waiting = () => build.CapturingTarget == BuildMacro.TargetBuildKey,
                Change = () => StartBuildCapture(BuildMacro.TargetBuildKey),
                Clear = () => ClearBuildKey(),
                Dots = p => TogglePopup(popupBuild, p.Left, p.Bottom + 8)
            });

            features.Add(new Feature
            {
                Id = "resetscroll",
                Title = "Reset Build on Scroll",
                Help = "Taps Edit, then the Reset Build key, on each scroll in the chosen direction",
                Enabled = () => resetScrollEnabled,
                SetEnabled = on => SetResetScrollEnabled(on),
                Key = () => resetScrollKey,
                Waiting = () => capturingResetScroll,
                Change = () => StartResetScrollCapture(),
                Clear = () => ClearResetScrollKey(),
                Dots = p => TogglePopup(popupResetScroll, p.Left, p.Bottom + 8)
            });

            features.Add(new Feature
            {
                Id = "sprint",
                Title = "Sprint",
                Help = "Reactivates Sprint when movement resumes, including after building",
                Enabled = () => sprint.Enabled,
                SetEnabled = on => SetExtraEnabled(sprint, on),
                Key = () => sprint.Key,
                Waiting = () => sprint.CapturingKey,
                Change = () => StartExtraCapture(sprint, true),
                Clear = () => ClearExtraKey(sprint),
                Dots = p => TogglePopup(popupSprint, p.Left, p.Bottom + 8)
            });

            features.Add(new Feature
            {
                Id = "pump",
                Title = "Pump Pullout",
                Help = "Switches to your weapon or pickaxe after the edit ends",
                Enabled = () => pump.Enabled,
                SetEnabled = on => SetExtraEnabled(pump, on),
                Key = () => pump.Key,
                Waiting = () => pump.CapturingKey,
                Change = () => StartExtraCapture(pump, true),
                Clear = () => ClearExtraKey(pump),
                Dots = p => TogglePopup(popupPump, p.Left, p.Bottom + 8)
            });
        }
        private static Point DefaultMainHome()
        {
            Rectangle wa = Screen.PrimaryScreen?.WorkingArea ?? SystemInformation.VirtualScreen;
            return new Point(wa.Left, wa.Top);
        }

        private static Point DefaultBuiltInPos(int col)
        {
            return new Point(Pad + SideW + PanGap + col * (PanW + PanGap), Pad);
        }

        private static Point DefaultCustomPos(int k)
        {
            return new Point(Pad + SideW + PanGap + (k % 4) * (PanW + PanGap), 214);
        }

        private int CustomCount()
        {
            int n = 0;

            foreach (TabInfo t in tabs)
            {
                if (t.Custom)
                    n++;
            }

            return n;
        }
        private TabInfo MakeTab(string id, string title, string glyph, bool custom,
            IList<string> featureIds, Point defPos)
        {
            string displayTitle = custom ? title : TText(title);
            TabInfo t = new TabInfo { Id = id, Title = displayTitle, Glyph = glyph, Custom = custom };

            foreach (string fid in featureIds)
            {
                if (FindFeature(fid) != null && !t.Features.Contains(fid))
                    t.Features.Add(fid);
            }

            int h = PanelCard.HeaderH + t.Features.Count * (RowH + RowGap) + 4;

            PanelCard p = new PanelCard
            {
                Title = displayTitle,
                Glyph = glyph,
                Bounds = new Rectangle(Location.X + defPos.X, Location.Y + defPos.Y, PanW, h)
            };

            p.SetFullHeight(h);
            t.Panel = p;

            for (int i = 0; i < t.Features.Count; i++)
            {
                Feature? feature = FindFeature(t.Features[i]);
                if (feature != null)
                    AddRow(p, i, feature);
            }

            foreach (TabState st in savedTabs)
            {
                if (st.Id != id)
                    continue;

                Rectangle desktop = SystemInformation.VirtualScreen;
                int x = Math.Max(desktop.Left, Math.Min(desktop.Right - PanW, Location.X + st.X));
                int y = Math.Max(desktop.Top, Math.Min(desktop.Bottom - PanelCard.HeaderH - 4, Location.Y + st.Y));

                p.Location = new Point(x, y);
                p.SetCollapsed(st.Collapsed);
                t.Closed = st.Closed;
                break;
            }

            p.Raised += () => RaisePanel(p);
            p.LayoutChanged += () => SaveSettings();
            p.CloseRequested += () => CloseTab(t);

            tabs.Add(t);

            if (!t.Closed && Visible)
                p.AnimateShow(this);

            return t;
        }

        private void RaisePanel(PanelCard p)
        {
            p.BringToFront();

            if (openPopup != null && openPopup.Visible)
                openPopup.BringToFront();
        }

        private void CloseTab(TabInfo t)
        {
            t.Closed = true;
            t.Panel.AnimateHide();

            HidePopups();
            SaveSettings();
        }
        private void OpenOrToggleTab(TabInfo t)
        {
            if (t.Closed)
            {
                t.Closed = false;
                t.Panel.AnimateShow(this);
                RaisePanel(t.Panel);
            }
            else
            {
                t.Panel.SetCollapsed(!t.Panel.Collapsed);
            }

            SaveSettings();
        }

        private void DeleteTab(TabInfo t)
        {
            if (!t.Custom)
                return;

            HidePopups();

            foreach (Feature f in features)
                f.Rows.RemoveAll(r => r.Panel == t.Panel);

            t.Panel.Close();
            t.Panel.Dispose();

            sidebar.Controls.Remove(t.Nav);
            t.Nav.Dispose();

            tabs.Remove(t);

            LayoutNav();
            SaveSettings();
        }

        private void AddTabNav(TabInfo t)
        {
            t.Nav = AddNav(sidebar, t.Title, t.Glyph, 0, true, false,
                () => OpenOrToggleTab(t),
                t.Custom ? (Action)(() => DeleteTab(t)) : null);

            tips.SetToolTip(t.Nav, TText(t.Custom
                ? "Click: open / collapse  |  Right click: delete tab"
                : "Click: open / collapse"));
        }

        private void LayoutNav()
        {
            int y = 70;

            foreach (TabInfo t in tabs)
            {
                t.Nav.Top = y;
                y += 42;
            }

            navNewTab.Top = y;
            navNewTab.Visible = CustomCount() < MaxCustomTabs;
            if (chkMoveTabsTogether != null)
                chkMoveTabsTogether.Top = y + 42;
        }

        private List<TabState> CaptureTabs()
        {
            if (tabs.Count == 0)
                return savedTabs;

            List<TabState> list = new List<TabState>();

            foreach (TabInfo t in tabs)
            {
                list.Add(new TabState
                {
                    Id = t.Id,
                    Title = t.Title,
                    Custom = t.Custom,
                    Features = new List<string>(t.Features),
                    X = t.Panel.StableLocation.X - StableMainLocation.X,
                    Y = t.Panel.StableLocation.Y - StableMainLocation.Y,
                    Closed = t.Closed,
                    Collapsed = t.Panel.Collapsed
                });
            }

            return list;
        }

        private void BuildNewTabModal()
        {
            newTabModal = NewPopup("New Tab", 420);
            newTabModal.Glyph = "+";

            newTabModal.Controls.Add(new TextLabel
            {
                Text = TText("Tab name"),
                Font = Ui.FSub,
                Tone = 1,
                Bounds = new Rectangle(20, 56, 200, 18)
            });

            txtTabName = new Field
            {
                Bounds = new Rectangle(20, 78, 380, 38)
            };

            txtTabName.Unit = "";
            txtTabName.Box.TextAlign = HorizontalAlignment.Left;
            txtTabName.Box.MaxLength = 18;
            txtTabName.Box.Text = TText("Custom");

            newTabModal.Controls.Add(txtTabName);

            newTabModal.Controls.Add(new SectionTitle
            {
                Text = TText("OPTIONS"),
                Bounds = new Rectangle(20, 130, 380, 18)
            });

            for (int i = 0; i < features.Count; i++)
            {
                CheckRow c = new CheckRow
                {
                    Title = TText(features[i].Title),
                    Bounds = new Rectangle(20, 154 + i * 32, 380, 28)
                };

                newTabModal.Controls.Add(c);
                chkFeatures.Add(c);
            }

            int by = 154 + features.Count * 32 + 8;

            GlassButton create = new GlassButton
            {
                Text = TText("CREATE TAB"),
                Bounds = new Rectangle(20, by, 150, 34)
            };

            create.Click += (s, e) => CreateCustomTab();
            newTabModal.Controls.Add(create);

            lblNewTabMsg = new TextLabel
            {
                Text = "",
                Font = Ui.FSub,
                Tone = 1,
                Bounds = new Rectangle(184, by + 8, 216, 18)
            };

            newTabModal.Controls.Add(lblNewTabMsg);

            newTabModal.Size = new Size(420, by + 34 + 18);
        }

        private void OpenNewTab()
        {
            txtTabName.Box.Text = TText("Custom") + " " + (CustomCount() + 1);

            foreach (CheckRow c in chkFeatures)
                c.SetOn(false);

            lblNewTabMsg.Text = "";

            Point newTabPoint = PointToScreen(new Point((WinW - newTabModal.Width) / 2, 40));
            TogglePopup(newTabModal, newTabPoint.X, newTabPoint.Y);
        }

        private void CreateCustomTab()
        {
            List<string> ids = new List<string>();

            for (int i = 0; i < chkFeatures.Count; i++)
            {
                if (chkFeatures[i].IsOn)
                    ids.Add(features[i].Id);
            }

            if (ids.Count == 0)
            {
                lblNewTabMsg.Text = TText("Select at least one option.");
                return;
            }

            if (CustomCount() >= MaxCustomTabs)
            {
                lblNewTabMsg.Text = TText("Maximum of 3 custom tabs.");
                return;
            }

            string name = txtTabName.Box.Text.Trim();

            if (name.Length == 0)
                name = TText("Custom");

            string id = "custom" + DateTime.UtcNow.Ticks;

            TabInfo t = MakeTab(id, name, "▤", true, ids, DefaultCustomPos(CustomCount()));

            AddTabNav(t);
            LayoutNav();

            HidePopups();
            RaisePanel(t.Panel);

            UpdateAllStatus();
            SaveSettings();
        }

        private void InitializeInterface()
        {
            Text = "BEH macro";

            AutoScaleMode = AutoScaleMode.None;
            ClientSize = new Size(WinW, WinH);
            BackColor = Ui.Key;
            TransparencyKey = Ui.Key;
            ForeColor = Ui.Fg;
            Font = new Font("Segoe UI", 9F, FontStyle.Regular);
            FormBorderStyle = FormBorderStyle.None;
            MaximizeBox = false;
            MinimizeBox = false;
            ShowInTaskbar = true;
            DoubleBuffered = true;
            TopMost = true;
            KeyPreview = true;
            Opacity = 0;

            KeyDown += (s, e) =>
            {
                if (e.KeyCode == Keys.Escape && openPopup != null)
                {
                    HidePopups();
                    e.Handled = true;
                }
            };
            StartPosition = FormStartPosition.Manual;

            Point defaultHome = DefaultMainHome();
            fxHome = savedMainWindowLocation.HasValue
                ? ClampToVirtualScreen(savedMainWindowLocation.Value, WinW, WinH)
                : defaultHome;
            Location = fxHome;

            fxTimer = new System.Windows.Forms.Timer { Interval = 8 };
            fxTimer.Tick += (s, e) => FxTick();
            sidebar = new SidebarCard
            {
                Bounds = new Rectangle(Pad, Pad, SideW, SideH)
            };

            sidebar.MouseDown += (s, e) =>
            {
                if (e.Button == MouseButtons.Left && e.Y < 64)
                    StartWindowDrag();
            };

            Controls.Add(sidebar);

            AddNav(sidebar, "Settings", "≡", SideH - 100, false, false, () => ShowSettings(0));
            BuildFeatures();

            MakeTab("editing", "Editing", "✎", false, new[] { "drag", "single", "double" }, DefaultBuiltInPos(0));
            MakeTab("building", "Building", "▣", false, new[] { "build", "walk", "ghost", "resetscroll" }, DefaultBuiltInPos(1));
            MakeTab("movement", "Movement", "⚡", false, new[] { "sprint" }, DefaultBuiltInPos(2));
            MakeTab("utility", "Utility", "⚙", false, new[] { "pump" }, DefaultBuiltInPos(3));

            int ci = 0;

            foreach (TabState st in savedTabs)
            {
                if (!st.Custom || st.Features == null || st.Features.Count == 0)
                    continue;

                if (ci >= MaxCustomTabs)
                    break;

                MakeTab(st.Id, st.Title, "▤", true, st.Features, DefaultCustomPos(ci));
                ci++;
            }

            foreach (TabInfo t in tabs)
                AddTabNav(t);

            navNewTab = AddNav(sidebar, "New Tab", "+", 0, false, true, () => OpenNewTab());

            chkMoveTabsTogether = new CheckRow
            {
                Title = TText("Move tabs together"),
                Sub = TText("Drag the menu to move all tabs"),
                Bounds = new Rectangle(10, 0, SideW - 20, 42)
            };
            chkMoveTabsTogether.SetOn(moveTabsTogether);
            chkMoveTabsTogether.Toggled += on =>
            {
                moveTabsTogether = on;
                SaveSettings();
            };
            tips.SetToolTip(chkMoveTabsTogether, TText("Drag the menu to move all tabs"));
            sidebar.Controls.Add(chkMoveTabsTogether);

            LayoutNav();
            previousMainLocation = Location;
            LocationChanged += SyncTabsWithMainLocation;
            PostAction pump = extras[0];
            PostAction sprint = extras[1];

            RowCard c;

            popupBuild = NewPopup("Place Build");

            c = PopupRow(popupBuild, "Delay", "Wait in milliseconds");
            build.TxtDelay = DelayControl(c, build.DelayMs, v => build.DelayMs = v);

            popupSprint = NewPopup("Sprint for Building");

            PopupRow(popupSprint, "How it works", "Taps Sprint after a build action.");

            c = PopupRow(popupSprint, "Delay", "Wait in milliseconds");
            sprint.TxtDelay = DelayControl(c, sprint.DelayMs, v => sprint.DelayMs = v);

            popupPump = NewPopup("Pump Pullout");

            c = PopupRow(popupPump, "Delay", "Wait in milliseconds");
            pump.TxtDelay = DelayControl(c, pump.DelayMs, v => pump.DelayMs = v);

            popupResetScroll = NewPopup("Reset Build on Scroll");

            PopupRow(popupResetScroll, "How it works", "Taps Edit, then Reset Build, on each scroll.");

            c = PopupRow(popupResetScroll, "Scroll direction", "Which way triggers the reset");

            TabBar dirBar = new TabBar
            {
                Items = new[] { TText("Scroll Down"), TText("Scroll Up") },
                Bounds = new Rectangle(c.Width - 14 - 220, (c.Height - 32) / 2, 220, 32)
            };

            dirBar.Selected = resetScrollUp ? 1 : 0;
            dirBar.Changed += i =>
            {
                resetScrollUp = i == 1;
                SaveSettings();
            };

            c.Controls.Add(dirBar);
            c.TextWidth = Math.Max(80, dirBar.Left - 14 - 12);
            BuildSettingsModal();
            BuildNewTabModal();
            tray = new NotifyIcon
            {
                Icon = this.Icon ?? SystemIcons.Application,
                Text = "BEH macro",
                Visible = true
            };

            ContextMenuStrip cm = new ContextMenuStrip();
            cm.Items.Add(TText("Show / hide"), null, (s, e) => ToggleMenu());
            cm.Items.Add(TText("Exit"), null, (s, e) => Close());
            trayMenu = cm;
            tray.ContextMenuStrip = trayMenu;
            tray.MouseClick += (s, e) =>
            {
                if (e.Button == MouseButtons.Left)
                    ToggleMenu();
            };
            fortniteExitTimer.Tick += FortniteExitTick;
            UpdateFortniteMonitor();

            UpdateMenuHint();
            UpdateAllStatus();
            interfaceReady = true;
            SaveSettings();
        }
        private volatile bool sprintArmed = true;
        private const int MaxScrollQueue = 3;
        private volatile bool resetScrollEnabled;
        private volatile Keys resetScrollKey = Keys.None;
        private volatile bool resetScrollUp;
        private volatile bool capturingResetScroll;
        private volatile INPUT[] resetScrollDownSeq = new INPUT[0];
        private volatile INPUT[] resetScrollUpSeq = new INPUT[0];
        private INPUT[] scrollEditUpSeq = new INPUT[0];
        private INPUT[] scrollResetUpSeq = new INPUT[0];
        private bool scrollEditDown;
        private bool scrollResetDown;
        private int scrollPending;
        private long scrollNextFree;
        private readonly object movementStateLock = new object();
        private readonly HashSet<Keys> movementKeysHeld = new HashSet<Keys>();
        private readonly bool[] buildPieceKeysHeld = new bool[BuildMacro.Pieces];

        private volatile Keys killKey = Keys.None;
        private volatile Keys hideKey = Keys.None;
        private volatile bool capturingKill;
        private volatile bool capturingHide;
        private bool hideHeld;
        private bool sanitizedKeys;
        private bool hideFromTaskbar;
        private bool moveTabsTogether;
        private bool syncingTabsToMain;
        private Point previousMainLocation;
        private int themeMode;
        private string language = "en";
        private List<PopupState> savedPopupPositions = new List<PopupState>();
        private sealed class AutoEdit
        {
            public byte Id;
            public bool IsDouble;

            public volatile Keys TriggerKey = Keys.None;
            public volatile bool Enabled;
            public volatile bool Capturing;
            public volatile bool Held;
            public long LastDownTicks;

            public bool EditDown;
            public bool ConfirmDown;
            public bool Cycled;
        }

        private readonly AutoEdit[] autos =
        {
            new AutoEdit { Id = 0, IsDouble = false },
            new AutoEdit { Id = 1, IsDouble = true }
        };

        private sealed class TileRef
        {
            public BindTile Tile = null!;
            public Func<Keys> Key = null!;
            public Func<bool> Waiting = null!;
            public Func<Keys>? SecondaryKey;
            public Func<bool>? SecondaryWaiting;
        }

        private readonly List<TileRef> tiles = new List<TileRef>();
        private void UpdateAllStatus()
        {
            foreach (DragMacro d in drags)
            {
                if (d.SegFps != null) d.SegFps.SetValue(targetFps);
            }
            foreach (Feature fe in features)
            {
                bool en = fe.Enabled();

                foreach (RowParts r in fe.Rows)
                    r.Seg.SetOn(en);
            }

            foreach (TileRef t in tiles)
            {
                Keys k = t.Key();
                t.Tile.KeyText = t.Waiting() ? "…" : (k == Keys.None ? "?" : KeyName(k));

                if (t.SecondaryKey != null && t.SecondaryWaiting != null)
                {
                    Keys secondaryKey = t.SecondaryKey();
                    t.Tile.SecondaryKeyText = t.SecondaryWaiting()
                        ? "…"
                        : (secondaryKey == Keys.None ? "?" : KeyName(secondaryKey));
                }
            }

            if (chkOnly != null) chkOnly.SetOn(onlyInFortnite);
            if (chkCloseWithFortnite != null) chkCloseWithFortnite.SetOn(closeWhenFortniteCloses);
            if (chkHide != null) chkHide.SetOn(hideFromTaskbar);
            if (chkPrecision != null) chkPrecision.SetOn(useRawMouse);
            if (chkRapid != null) chkRapid.SetOn(hotWhileActive);

            int selectedTheme = themeMode;
            if (tabTheme != null && tabTheme.Selected != selectedTheme)
                tabTheme.Selected = selectedTheme;

            if (lblFpsInfo != null)
            {
                string info = TText("Confirm delay: ") + DragDelayMs() + " ms " +
                    (language == "pt" ? "a " : "at ") + targetFps + " FPS";

                if (lblFpsInfo.Text != info)
                    lblFpsInfo.Text = info;
            }
        }

        private void ResetCaptureFlags()
        {
            foreach (DragMacro d in drags)
                d.Cap = -1;

            foreach (AutoEdit a in autos)
                a.Capturing = false;

            foreach (PostAction pa in extras)
            {
                pa.CapturingKey = false;
                pa.CapturingToggle = false;
            }

            build.CapturingTarget = -1;

            capturingMenu = false;
            capturingKill = false;
            capturingHide = false;
            capturingResetScroll = false;
        }

        private void CancelAllCaptures()
        {
            ResetCaptureFlags();
            UpdateAllStatus();
        }

        private bool AnyCapturing()
        {
            foreach (DragMacro d in drags)
            {
                if (d.Cap >= 0)
                    return true;
            }

            foreach (AutoEdit a in autos)
            {
                if (a.Capturing)
                    return true;
            }

            for (int i = 0; i < extras.Length; i++)
            {
                if (extras[i].CapturingKey || extras[i].CapturingToggle)
                    return true;
            }

            return build.CapturingTarget >= 0 || capturingMenu || capturingKill || capturingHide || capturingResetScroll;
        }
        private void StartDragCapture(DragMacro d, int which)
        {
            CancelAllCaptures();

            d.Cap = which;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearDragKey(DragMacro d, int which)
        {
            CancelAllCaptures();

            if (which == 0)
            {
                d.ActionKey = Keys.None;
                d.ActionHeld = false;
                RefreshDragSeqs(d);
                Post(CmdRelease, d.Id);
            }
            else
            {
                d.ConfirmKey = Keys.None;
                RefreshDragSeqs(d);
            }

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void SetMacroEnabled(DragMacro d, bool enabled)
        {
            d.Enabled = enabled;

            if (!enabled)
                Post(CmdRelease, d.Id);

            SaveSettings();
            RunUi(UpdateAllStatus);
        }

        private void StartAutoCapture(AutoEdit a)
        {
            CancelAllCaptures();

            a.Capturing = true;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearAutoKey(AutoEdit a)
        {
            CancelAllCaptures();

            a.TriggerKey = Keys.None;
            a.Held = false;

            Post(CmdAutoRelease, a.Id);

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void SetAutoEnabled(AutoEdit a, bool enabled)
        {
            a.Enabled = enabled;

            if (!enabled)
                Post(CmdAutoRelease, a.Id);

            SaveSettings();
            RunUi(UpdateAllStatus);
        }

        private void StartKillCapture()
        {
            CancelAllCaptures();

            capturingKill = true;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearKillKey()
        {
            CancelAllCaptures();

            killKey = Keys.None;

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void StartHideCapture()
        {
            CancelAllCaptures();

            capturingHide = true;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearHideKey()
        {
            CancelAllCaptures();

            hideKey = Keys.None;
            hideHeld = false;

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void StartExtraCapture(PostAction pa, bool forKey)
        {
            CancelAllCaptures();

            if (forKey)
                pa.CapturingKey = true;
            else
                pa.CapturingToggle = true;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearExtraToggle(PostAction pa)
        {
            CancelAllCaptures();

            pa.ToggleKey = Keys.None;
            pa.ToggleHeld = false;

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void ClearExtraKey(PostAction pa)
        {
            CancelAllCaptures();

            pa.Key = Keys.None;
            pa.Seq = new INPUT[0];

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void SetExtraEnabled(PostAction pa, bool enabled)
        {
            pa.Enabled = enabled;
            if (enabled && pa.SprintGate)
                sprintArmed = true;

            SaveSettings();
            RunUi(UpdateAllStatus);
        }

        private void RefreshResetScrollSeqs()
        {
            Keys k = resetScrollKey;

            resetScrollDownSeq = k == Keys.None ? new INPUT[0] : BuildInputDownSeq(k);
            resetScrollUpSeq = k == Keys.None ? new INPUT[0] : BuildInputUpSeq(k);
        }

        private void StartResetScrollCapture()
        {
            CancelAllCaptures();

            capturingResetScroll = true;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearResetScrollKey()
        {
            CancelAllCaptures();

            resetScrollKey = Keys.None;
            RefreshResetScrollSeqs();

            Post(CmdScrollCancel);

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void SetResetScrollEnabled(bool enabled)
        {
            resetScrollEnabled = enabled;

            if (!enabled)
                Post(CmdScrollCancel);

            SaveSettings();
            RefreshMouseHook();
            RunUi(UpdateAllStatus);
        }
        private void HandleScroll(bool up)
        {
            if (!resetScrollEnabled || resetScrollKey == Keys.None)
                return;

            if (up != resetScrollUp)
                return;

            if (onlyInFortnite && !QueryGameFocus())
                return;

            Post(CmdScrollReset);
        }
        private void ReleaseScrollKeys()
        {
            INPUT[]? seq = null;

            if (scrollEditDown)
            {
                scrollEditDown = false;
                seq = Concat(seq, scrollEditUpSeq, null);
            }

            if (scrollResetDown)
            {
                scrollResetDown = false;
                seq = Concat(seq, scrollResetUpSeq, null);
            }

            Emit(seq);
        }
        private void CancelScrollReset()
        {
            for (int i = timeline.Count - 1; i >= 0; i--)
            {
                if (timeline[i].kind >= K_ScrollEditDown && timeline[i].kind <= K_ScrollResetUp)
                    timeline.RemoveAt(i);
            }

            ReleaseScrollKeys();

            scrollPending = 0;
            scrollNextFree = 0;
        }

        private static bool IsMovementInputKey(Keys key)
        {
            return key == Keys.W || key == Keys.A || key == Keys.S || key == Keys.D ||
                   key == Keys.Up || key == Keys.Left || key == Keys.Down || key == Keys.Right;
        }

        private bool AnyMovementInputHeld()
        {
            lock (movementStateLock)
                return movementKeysHeld.Count > 0;
        }

        private void TriggerSprintIfArmed()
        {
            PostAction sprint = extras[1];
            if (!sprint.Enabled || sprint.Key == Keys.None || sprint.Seq == null || sprint.Seq.Length == 0 || !sprintArmed)
                return;

            sprintArmed = false;
            Post(CmdSprint, 1);
        }

        private void TrackMovementInput(Keys key, bool down)
        {
            bool movementStopped = false;

            lock (movementStateLock)
            {
                if (down)
                {
                    movementKeysHeld.Add(key);
                }
                else if (movementKeysHeld.Remove(key) && movementKeysHeld.Count == 0)
                {
                    movementStopped = true;
                }
            }
            if (movementStopped)
                sprintArmed = true;
        }

        private bool TrackBuildPieceForSprint(Keys key, bool down)
        {
            bool matched = false;
            bool anyBuildPieceHeld = false;

            for (int i = 0; i < BuildMacro.Pieces; i++)
            {
                if (build.PieceKeys[i] == Keys.None || key != build.PieceKeys[i])
                    continue;

                matched = true;
                if (down)
                {
                    buildPieceKeysHeld[i] = true;
                    sprintArmed = true;
                }
                else
                {
                    buildPieceKeysHeld[i] = false;
                }
            }

            if (!matched || down)
                return false;

            for (int i = 0; i < buildPieceKeysHeld.Length; i++)
                anyBuildPieceHeld |= buildPieceKeysHeld[i];

            return !anyBuildPieceHeld;
        }

        private void StartBuildCapture(int target)
        {
            CancelAllCaptures();

            build.CapturingTarget = target;

            RefreshMouseHook();

            UpdateAllStatus();
        }

        private void ClearBuildKey()
        {
            CancelAllCaptures();

            build.BuildKey = Keys.None;

            RefreshBuildSeq();
            OnPlaceKeyChanged();

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void ClearBuildPiece(int index)
        {
            CancelAllCaptures();

            if (index < 0 || index >= BuildMacro.Pieces)
                return;

            build.PieceKeys[index] = Keys.None;
            build.Held[index] = false;
            buildPieceKeysHeld[index] = false;

            if (!AnyPieceHeld())
                Post(CmdBuildRelease);

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void ClearBuildWalkKey()
        {
            CancelAllCaptures();

            build.WalkKey = Keys.None;
            build.WalkHeld = false;

            if (!AnyPieceHeld())
                Post(CmdBuildRelease);

            SaveSettings();
            RefreshMouseHook();
            UpdateAllStatus();
        }

        private void SetBuildEnabled(bool enabled)
        {
            if (enabled && ghostEnabled)
                SetGhostEnabled(false);

            build.Enabled = enabled;

            SaveSettings();
            RunUi(UpdateAllStatus);
        }

        private void SetWalkEnabled(bool enabled)
        {
            if (enabled && ghostEnabled)
                SetGhostEnabled(false);

            if (!enabled && build.WalkHeld)
            {
                build.WalkHeld = false;

                if (!AnyPieceHeld())
                    Post(CmdBuildRelease);
            }

            build.WalkEnabled = enabled;

            SaveSettings();
            RunUi(UpdateAllStatus);
        }
        private Keys ghostKey { get { return build.BuildKey; } }
        private volatile bool ghostEnabled;

        private volatile INPUT[] ghostDownSeq = new INPUT[0];
        private volatile INPUT[] ghostUpSeq = new INPUT[0];
        private INPUT[] activeGhostUp = new INPUT[0];
        private bool ghostDown;

        private void RefreshGhostSeqs()
        {
            Keys k = ghostKey;

            ghostDownSeq = k == Keys.None ? new INPUT[0] : BuildInputDownSeq(k);
            ghostUpSeq = k == Keys.None ? new INPUT[0] : BuildInputUpSeq(k);
        }

        private void SetGhostEnabled(bool on)
        {
            if (on)
            {
                build.Enabled = false;
                SetWalkEnabled(false);
            }

            ghostEnabled = on;
            gameFocused = QueryGameFocus();
            ApplyGhostOutput(on && gameFocused);

            SaveSettings();
            RunUi(UpdateAllStatus);
        }

        private void ApplyGhostOutput(bool shouldHold)
        {
            lock (sendLock)
            {
                if (shouldHold)
                {
                    RefreshGhostSeqs();
                    if (!ghostDown && ghostDownSeq.Length > 0)
                    {
                        activeGhostUp = ghostUpSeq;
                        ghostDown = true;
                        if (!buildDown)
                            Emit(ghostDownSeq);
                    }
                }
                else if (ghostDown)
                {
                    ghostDown = false;
                    if (!buildDown)
                        Emit(activeGhostUp);
                }
            }
        }
        private void OnPlaceKeyChanged()
        {
            bool was = ghostEnabled;

            lock (sendLock)
            {
                if (ghostDown)
                {
                    ghostDown = false;
                    if (!buildDown)
                        Emit(activeGhostUp);
                }

                RefreshGhostSeqs();

                if (was && gameFocused && build.BuildKey != Keys.None && ghostDownSeq.Length > 0)
                {
                    activeGhostUp = ghostUpSeq;
                    ghostDown = true;
                    if (!buildDown)
                        Emit(ghostDownSeq);
                }
                else if (was && build.BuildKey == Keys.None)
                {
                    ghostEnabled = false;
                }
            }

            RunUi(UpdateAllStatus);
        }
        private void KillNow()
        {
            try
            {
                if (Monitor.TryEnter(sendLock, 100))
                {
                    try
                    {
                        DragMacro d = drags[0];

                        if (d.ConfirmDown)
                            Emit(d.ActiveConfirmUp);

                        foreach (AutoEdit a in autos)
                        {
                            if (a.EditDown) Emit(d.SeqEditUp);
                            if (a.ConfirmDown) Emit(d.SeqConfirmUp);
                        }

                        if (buildDown || ghostDown)
                            Emit(buildDown ? activeBuildUpSeq : activeGhostUp);

                        ReleaseScrollKeys();

                        buildDown = false;
                        ghostDown = false;
                    }
                    finally
                    {
                        Monitor.Exit(sendLock);
                    }
                }
            }
            catch
            {
            }

            try
            {
                if (tray != null)
                    tray.Visible = false;
            }
            catch
            {
            }

            Environment.Exit(0);
        }
        private INPUT[] CollectExtras(INPUT[]? seq, byte prof, long now)
        {
            seq ??= Array.Empty<INPUT>();
            for (int i = 0; i < extras.Length; i++)
            {
                PostAction pa = extras[i];

                if (!pa.Enabled || pa.Seq == null || pa.Seq.Length == 0)
                    continue;

                if (pa.SprintGate)
                    continue;

                if (pa.DelayMs <= 0)
                {
                    seq = Concat(seq, pa.Seq, null);
                }
                else
                {
                    long delayTicks = (long)(pa.DelayMs * (Stopwatch.Frequency / 1000.0));
                    Schedule(now + delayTicks, pa.Kind, prof);
                    SortTimeline();
                }
            }

            return seq;
        }
        private void ExecuteAuto(Sched head, long curr)
        {
            if (head.prof >= autos.Length)
                return;

            AutoEdit a = autos[head.prof];
            DragMacro d = drags[0];

            switch (head.kind)
            {
                case K_AutoEditDown:
                    a.EditDown = true;
                    Emit(d.SeqEditDown);
                    break;

                case K_AutoEditUp:
                    a.EditDown = false;
                    Emit(d.SeqEditUp);
                    break;

                case K_AutoConfirmDown:
                    a.ConfirmDown = true;
                    Emit(d.SeqConfirmDown);
                    break;

                case K_AutoConfirmUp:
                    a.ConfirmDown = false;

                    if (a.IsDouble)
                        Emit(d.SeqConfirmUp);
                    else
                        Emit(CollectExtras(d.SeqConfirmUp, head.prof, curr));
                    break;

                case K_AutoCycle:
                    if (a.Enabled && a.Held)
                    {
                        a.Cycled = true;

                        long h = (long)(DragDelayMs() * (Stopwatch.Frequency / 1000.0));
                        if (h < 1) h = 1;

                        long t = curr;
                        bool sendEdit = d.ActionKey != Keys.None;

                        if (sendEdit)
                        {
                            a.EditDown = true;
                            Emit(d.SeqEditDown);
                            Schedule(t + h, K_AutoEditUp, head.prof);
                        }

                        t += h;

                        Schedule(t, K_AutoConfirmDown, head.prof);
                        Schedule(t + h, K_AutoConfirmUp, head.prof);
                        Schedule(curr + (sendEdit ? 3 * h : 2 * h), K_AutoCycle, head.prof);

                        SortTimeline();
                    }
                    break;
            }
        }

        private void RefreshBuildSeq()
        {
            Keys k = build.BuildKey;

            if (k == Keys.None)
            {
                build.DownSeq = Array.Empty<INPUT>();
                build.UpSeq = Array.Empty<INPUT>();
                return;
            }

            build.DownSeq = BuildInputDownSeq(k);
            build.UpSeq = BuildInputUpSeq(k);
        }

        private bool AnyPieceHeld()
        {
            for (int i = 0; i < BuildMacro.Pieces; i++)
            {
                if (build.Held[i])
                    return true;
            }

            return build.WalkHeld;
        }

        private static INPUT[] Concat(INPUT[]? a, INPUT[]? b, INPUT[]? c)
        {
            int lenA = a == null ? 0 : a.Length;
            int lenB = b == null ? 0 : b.Length;
            int lenC = c == null ? 0 : c.Length;

            INPUT[] result = new INPUT[lenA + lenB + lenC];

            int offset = 0;

            if (a != null && lenA > 0) { Array.Copy(a, 0, result, offset, lenA); offset += lenA; }
            if (b != null && lenB > 0) { Array.Copy(b, 0, result, offset, lenB); offset += lenB; }
            if (c != null && lenC > 0) { Array.Copy(c, 0, result, offset, lenC); }

            return result;
        }

        private void RefreshDragSeqs(DragMacro d)
        {
            Keys c = d.ConfirmKey;
            Keys ek = d.ActionKey;

            d.SeqEditDown = ek == Keys.None ? new INPUT[0] : BuildInputDownSeq(ek);
            d.SeqEditUp = ek == Keys.None ? new INPUT[0] : BuildInputUpSeq(ek);

            d.SeqConfirmDown = c == Keys.None ? new INPUT[0] : BuildInputDownSeq(c);
            d.SeqConfirmUp = c == Keys.None ? new INPUT[0] : BuildInputUpSeq(c);
        }

        private void HookThreadMain()
        {
            hookThreadId = GetCurrentThreadId();

            IntPtr mmcss = EnterGameScheduling();

            keyboardProc = KeyboardHookCallback;
            mouseProc = MouseHookCallback;
            foregroundProc = ForegroundChanged;

            hookModule = GetModuleHandle(string.Empty);

            keyboardHook = SetWindowsHookEx(WH_KEYBOARD_LL, keyboardProc, hookModule, 0);

            try
            {
                rawBuf = Marshal.AllocHGlobal(64);

                rawWindow = CreateWindowEx(
                    0, "STATIC", "BEHRaw", 0, 0, 0, 0, 0,
                    new IntPtr(-3), IntPtr.Zero, IntPtr.Zero, IntPtr.Zero);
            }
            catch
            {
                rawWindow = IntPtr.Zero;
            }

            UpdateMouseHook();

            foregroundHook = SetWinEventHook(
                EVENT_SYSTEM_FOREGROUND, EVENT_SYSTEM_FOREGROUND,
                IntPtr.Zero, foregroundProc, 0, 0, WINEVENT_OUTOFCONTEXT);

            UpdateGameFocus();

            while (GetMessage(out MSG msg, IntPtr.Zero, 0, 0) > 0)
            {
                if (msg.message == WM_REFRESH_HOOKS)
                {
                    UpdateMouseHook();
                }
                else if (msg.message == WM_INPUT)
                {
                    ProcessRawMouse(msg.lParam);
                    DispatchMessage(ref msg);
                }
                else
                {
                    DispatchMessage(ref msg);
                }
            }

            SetRawMouse(false);

            if (rawWindow != IntPtr.Zero) DestroyWindow(rawWindow);
            if (rawBuf != IntPtr.Zero) Marshal.FreeHGlobal(rawBuf);

            if (keyboardHook != IntPtr.Zero) UnhookWindowsHookEx(keyboardHook);
            mouseHookInputActive = false;
            if (mouseHook != IntPtr.Zero) UnhookWindowsHookEx(mouseHook);
            if (foregroundHook != IntPtr.Zero) UnhookWinEvent(foregroundHook);

            LeaveGameScheduling(mmcss);
        }

        private static bool IsMouseKey(Keys k)
        {
            return
                k == Keys.LButton ||
                k == Keys.RButton ||
                k == Keys.MButton ||
                k == Keys.XButton1 ||
                k == Keys.XButton2;
        }

        private bool AnyConfiguredMouseKey()
        {
            if (IsMouseKey(menuKey) || IsMouseKey(killKey) || IsMouseKey(hideKey))
                return true;

            foreach (AutoEdit a in autos)
            {
                if (IsMouseKey(a.TriggerKey))
                    return true;
            }

            foreach (DragMacro d in drags)
            {
                if (IsMouseKey(d.ActionKey) || IsMouseKey(d.ConfirmKey))
                    return true;
            }

            for (int i = 0; i < extras.Length; i++)
            {
                if (IsMouseKey(extras[i].Key) || IsMouseKey(extras[i].ToggleKey))
                    return true;
            }

            if (IsMouseKey(build.BuildKey) || IsMouseKey(build.WalkKey))
                return true;

            for (int i = 0; i < BuildMacro.Pieces; i++)
            {
                if (IsMouseKey(build.PieceKeys[i]))
                    return true;
            }

            return false;
        }

        private void UpdateMouseHook()
        {
            bool need = AnyCapturing() || AnyConfiguredMouseKey() || (resetScrollEnabled && resetScrollKey != Keys.None);

            if (!need)
            {
                mouseHookInputActive = false;
                SetRawMouse(false);

                if (mouseHook != IntPtr.Zero)
                {
                    UnhookWindowsHookEx(mouseHook);
                    mouseHook = IntPtr.Zero;
                }

                return;
            }
            bool rawReady = useRawMouse && SetRawMouse(true);

            if (mouseHook == IntPtr.Zero)
            {
                mouseHook = SetWindowsHookEx(WH_MOUSE_LL, mouseProc, hookModule, 0);
            }

            mouseHookInputActive = mouseHook != IntPtr.Zero;

            if (mouseHookInputActive)
                SetRawMouse(useRawMouse);
            else if (!rawReady)
                SetRawMouse(true);
        }

        private bool SetRawMouse(bool on)
        {
            if (rawWindow == IntPtr.Zero)
                return false;

            if (on == rawRegistered)
                return on;

            try
            {
                RAWINPUTDEVICE[] d = new RAWINPUTDEVICE[1];

                d[0].usUsagePage = 0x01;
                d[0].usUsage = 0x02;
                d[0].dwFlags = on ? RIDEV_INPUTSINK : RIDEV_REMOVE;
                d[0].hwndTarget = on ? rawWindow : IntPtr.Zero;

                bool ok = RegisterRawInputDevices(d, 1, (uint)Marshal.SizeOf(typeof(RAWINPUTDEVICE)));

                if (ok)
                    rawRegistered = on;

                return on && ok;
            }
            catch
            {
                return false;
            }
        }

        private void ProcessRawMouse(IntPtr hRaw)
        {
            if (mouseHookInputActive)
                return;

            try
            {
                if (rawBuf == IntPtr.Zero)
                    return;

                uint hdr = (uint)(8 + IntPtr.Size * 2);
                uint size = 64;

                uint got = GetRawInputData(hRaw, RID_INPUT, rawBuf, ref size, hdr);

                if (got == 0xFFFFFFFF || got < hdr + 24)
                    return;

                if (Marshal.ReadInt32(rawBuf, 0) != 0)
                    return;

                uint extra = (uint)Marshal.ReadInt32(rawBuf, (int)hdr + 20);
                if (extra == MacroMouseMarker)
                    return;

                ushort flags = (ushort)Marshal.ReadInt16(rawBuf, (int)hdr + 4);

                if (flags == 0)
                    return;

                if ((flags & 0x0001) != 0) HandleInput(Keys.LButton, true);
                if ((flags & 0x0002) != 0) HandleInput(Keys.LButton, false);
                if ((flags & 0x0004) != 0) HandleInput(Keys.RButton, true);
                if ((flags & 0x0008) != 0) HandleInput(Keys.RButton, false);
                if ((flags & 0x0010) != 0) HandleInput(Keys.MButton, true);
                if ((flags & 0x0020) != 0) HandleInput(Keys.MButton, false);
                if ((flags & 0x0040) != 0) HandleInput(Keys.XButton1, true);
                if ((flags & 0x0080) != 0) HandleInput(Keys.XButton1, false);
                if ((flags & 0x0100) != 0) HandleInput(Keys.XButton2, true);
                if ((flags & 0x0200) != 0) HandleInput(Keys.XButton2, false);
                if ((flags & 0x0400) != 0)
                {
                    short wheel = Marshal.ReadInt16(rawBuf, (int)hdr + 6);

                    if (wheel != 0)
                        HandleScroll(wheel > 0);
                }
            }
            catch
            {
            }
        }

        private void RefreshMouseHook()
        {
            if (hookThreadId != 0)
                PostThreadMessage(hookThreadId, WM_REFRESH_HOOKS, IntPtr.Zero, IntPtr.Zero);
        }

        private void ForegroundChanged(
            IntPtr hWinEventHook, uint eventType, IntPtr hwnd,
            int idObject, int idChild, uint dwEventThread, uint dwmsEventTime)
        {
            UpdateGameFocus();
        }
        private bool QueryGameFocus()
        {
            try
            {
                IntPtr hwnd = GetForegroundWindow();

                if (hwnd == IntPtr.Zero)
                    return false;

                GetWindowThreadProcessId(hwnd, out uint pid);
                return IsFortnitePidCached(pid);
            }
            catch
            {
                return false;
            }
        }

        private void UpdateGameFocus()
        {
            bool focused = QueryGameFocus();
            if (gameFocused == focused)
                return;

            gameFocused = focused;
            if (ghostEnabled)
                ApplyGhostOutput(focused);
        }

        private static readonly Dictionary<uint, KeyValuePair<bool, long>> pidCache =
            new Dictionary<uint, KeyValuePair<bool, long>>();
        private static readonly long PidCachePosTicks = 60L * Stopwatch.Frequency;
        private static readonly long PidCacheNegTicks = 3L * Stopwatch.Frequency;

        private static bool IsFortnitePidCached(uint pid)
        {
            if (pid == 0) return false;

            long now = Stopwatch.GetTimestamp();

            KeyValuePair<bool, long> hit;

            if (pidCache.TryGetValue(pid, out hit))
            {
                long ttl = hit.Key ? PidCachePosTicks : PidCacheNegTicks;

                if (now - hit.Value < ttl)
                    return hit.Key;
            }

            bool result = IsFortnitePid(pid);

            if (pidCache.Count > 128)
                pidCache.Clear();

            pidCache[pid] = new KeyValuePair<bool, long>(result, now);

            return result;
        }

        private static bool IsFortnitePid(uint pid)
        {
            if (pid == 0) return false;

            IntPtr h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, false, pid);

            if (h != IntPtr.Zero)
            {
                try
                {
                    var sb = new StringBuilder(1024);
                    uint size = (uint)sb.Capacity;

                    if (QueryFullProcessImageName(h, 0, sb, ref size))
                    {
                        string exePath = sb.ToString();
                        if (exePath.IndexOf("fortnite", StringComparison.OrdinalIgnoreCase) >= 0)
                            return true;
                    }
                }
                catch
                {
                }
                finally
                {
                    CloseHandle(h);
                }
            }

            try
            {
                using (Process p = Process.GetProcessById((int)pid))
                {
                    return p.ProcessName.IndexOf("fortnite", StringComparison.OrdinalIgnoreCase) >= 0;
                }
            }
            catch
            {
                return false;
            }
        }

        private IntPtr KeyboardHookCallback(int nCode, IntPtr wParam, IntPtr lParam)
        {
            if (nCode >= 0)
            {
                try
                {
                    int msg = (int)wParam;

                    bool down = msg == WM_KEYDOWN || msg == WM_SYSKEYDOWN;
                    bool up = msg == WM_KEYUP || msg == WM_SYSKEYUP;

                    if (down || up)
                    {
                        uint vkCode = (uint)Marshal.ReadInt32(lParam, 0);
                        uint flags = (uint)Marshal.ReadInt32(lParam, 8);

                        if ((flags & LLKHF_INJECTED) == 0)
                            HandleInput(Normalize((Keys)vkCode), down);
                    }
                }
                catch
                {
                }
            }

            return CallNextHookEx(keyboardHook, nCode, wParam, lParam);
        }

        private IntPtr MouseHookCallback(int nCode, IntPtr wParam, IntPtr lParam)
        {
            if (nCode >= 0)
            {
                try
                {
                    int msg = (int)wParam;

                    if (msg == WM_LBUTTONDOWN || msg == WM_LBUTTONUP ||
                        msg == WM_RBUTTONDOWN || msg == WM_RBUTTONUP ||
                        msg == WM_MBUTTONDOWN || msg == WM_MBUTTONUP ||
                        msg == WM_XBUTTONDOWN || msg == WM_XBUTTONUP)
                    {
                        uint mouseData = (uint)Marshal.ReadInt32(lParam, 8);
                        uint flags = (uint)Marshal.ReadInt32(lParam, 12);

                        if ((flags & LLMHF_INJECTED) == 0)
                        {
                            bool down =
                                msg == WM_LBUTTONDOWN || msg == WM_RBUTTONDOWN ||
                                msg == WM_MBUTTONDOWN || msg == WM_XBUTTONDOWN;

                            Keys key;

                            if (msg == WM_LBUTTONDOWN || msg == WM_LBUTTONUP)
                                key = Keys.LButton;
                            else if (msg == WM_RBUTTONDOWN || msg == WM_RBUTTONUP)
                                key = Keys.RButton;
                            else if (msg == WM_MBUTTONDOWN || msg == WM_MBUTTONUP)
                                key = Keys.MButton;
                            else
                                key = ((mouseData >> 16) & 0xFFFF) == 1 ? Keys.XButton1 : Keys.XButton2;

                            HandleInput(key, down);
                        }
                    }
                    else if (msg == WM_MOUSEWHEEL)
                    {
                        uint wheelData = (uint)Marshal.ReadInt32(lParam, 8);
                        uint wheelFlags = (uint)Marshal.ReadInt32(lParam, 12);

                        if ((wheelFlags & LLMHF_INJECTED) == 0)
                        {
                            short delta = unchecked((short)((wheelData >> 16) & 0xFFFF));

                            if (delta != 0)
                                HandleScroll(delta > 0);
                        }
                    }
                }
                catch
                {
                }
            }

            return CallNextHookEx(mouseHook, nCode, wParam, lParam);
        }

        private void HandleWalk(Keys key, bool down)
        {
            if (build.WalkKey == Keys.None || key != build.WalkKey)
                return;

            if (!build.WalkEnabled)
            {
                build.WalkHeld = false;
                return;
            }

            if (down)
            {
                long now = Stopwatch.GetTimestamp();

                if (build.WalkHeld && !IsMouseKey(key))
                {
                    bool stale = now - build.WalkLastDownTicks > StaleRepeatTicks;

                    build.WalkLastDownTicks = now;

                    if (!stale || (GetAsyncKeyState((int)key) & 0x8000) != 0)
                        return;
                }

                build.WalkLastDownTicks = now;
                build.WalkHeld = true;

                if (!build.WalkEnabled)
                    return;

                if (onlyInFortnite && !gameFocused)
                    return;

                Post(CmdBuildPress);
            }
            else
            {
                if (!build.WalkHeld)
                    return;

                build.WalkHeld = false;

                if (!AnyPieceHeld())
                    Post(CmdBuildRelease);
            }
        }

        private bool HandleCapture(Keys key)
        {
            if ((capturingMenu || capturingKill || capturingHide) && IsMouseKey(key))
                return true;
            if (capturingMenu)
            {
                ResetCaptureFlags();

                menuKey = key;
                menuHeld = true;

                RunUi(() =>
                {
                    UpdateMenuHint();
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }
            if (capturingKill)
            {
                ResetCaptureFlags();

                killKey = key;

                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }
            if (capturingHide)
            {
                ResetCaptureFlags();

                hideKey = key;
                hideHeld = true;

                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }
            for (int i = 0; i < autos.Length; i++)
            {
                AutoEdit a = autos[i];

                if (!a.Capturing)
                    continue;

                ResetCaptureFlags();

                a.TriggerKey = key;
                a.Held = true;
                a.LastDownTicks = Stopwatch.GetTimestamp();

                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }

            for (int i = 0; i < extras.Length; i++)
            {
                PostAction pa = extras[i];

                if (!pa.CapturingKey && !pa.CapturingToggle)
                    continue;

                bool isKey = pa.CapturingKey;

                ResetCaptureFlags();

                if (isKey)
                {
                    pa.Key = key;
                    pa.Seq = BuildInputSeq(key);
                }
                else
                {
                    pa.ToggleKey = key;
                    pa.ToggleHeld = true;
                }

                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }
            if (capturingResetScroll)
            {
                ResetCaptureFlags();

                resetScrollKey = key;
                RefreshResetScrollSeqs();

                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }

            if (build.CapturingTarget >= 0)
            {
                int target = build.CapturingTarget;

                ResetCaptureFlags();

                if (target < BuildMacro.Pieces)
                {
                    build.PieceKeys[target] = key;
                    build.Held[target] = true;
                    build.LastDownTicks[target] = Stopwatch.GetTimestamp();
                }
                else if (target == BuildMacro.TargetBuildKey)
                {
                    build.BuildKey = key;
                    RefreshBuildSeq();
                    OnPlaceKeyChanged();
                }
                else if (target == BuildMacro.TargetWalkKey)
                {
                    build.WalkKey = key;
                    build.WalkHeld = true;
                    build.WalkLastDownTicks = Stopwatch.GetTimestamp();
                }
                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }

            for (int i = 0; i < drags.Length; i++)
            {
                DragMacro d = drags[i];

                if (d.Cap < 0)
                    continue;

                int which = d.Cap;

                ResetCaptureFlags();

                if (which == 0)
                {
                    d.ActionKey = key;
                    d.ActionHeld = true;
                }
                else
                {
                    d.ConfirmKey = key;
                }

                RefreshDragSeqs(d);

                RunUi(() =>
                {
                    SaveSettings();
                    UpdateAllStatus();
                });

                RefreshMouseHook();
                return true;
            }

            return false;
        }

        private bool IsBoundKey(Keys key)
        {
            for (int i = 0; i < autos.Length; i++)
            {
                if (autos[i].TriggerKey != Keys.None && key == autos[i].TriggerKey)
                    return true;
            }

            for (int i = 0; i < drags.Length; i++)
            {
                if (key == drags[i].ActionKey)
                    return true;
            }

            for (int i = 0; i < extras.Length; i++)
            {
                if (key == extras[i].ToggleKey)
                    return true;
            }

            if (key == build.WalkKey)
                return true;
            if (build.BuildKey != Keys.None && key == build.BuildKey)
                return true;

            for (int i = 0; i < BuildMacro.Pieces; i++)
            {
                if (key == build.PieceKeys[i])
                    return true;
            }

            return false;
        }

        private void HandleReleaseAlways(Keys key)
        {
            for (int i = 0; i < extras.Length; i++)
            {
                if (key == extras[i].ToggleKey)
                    extras[i].ToggleHeld = false;
            }
            for (int i = 0; i < BuildMacro.Pieces; i++)
            {
                if (build.PieceKeys[i] != Keys.None && key == build.PieceKeys[i] && build.Held[i])
                {
                    build.Held[i] = false;

                    if (!AnyPieceHeld())
                        Post(CmdBuildRelease);
                }
            }
            for (int i = 0; i < drags.Length; i++)
            {
                DragMacro d = drags[i];

                if (d.ActionKey != Keys.None && key == d.ActionKey && d.ActionHeld)
                {
                    d.ActionHeld = false;

                    if (d.Enabled)
                        Post(CmdRelease, d.Id);
                }
            }
            for (int i = 0; i < autos.Length; i++)
            {
                AutoEdit a = autos[i];

                if (a.TriggerKey != Keys.None && key == a.TriggerKey && a.Held)
                {
                    a.Held = false;

                    if (a.Enabled)
                        Post(CmdAutoRelease, a.Id);
                }
            }
        }

        private void HandleInput(Keys key, bool down)
        {
            TrackPhysicalMouseButton(key, down);

            if (down && HandleCapture(key))
                return;
            if (menuKey != Keys.None && key == menuKey)
            {
                if (down)
                {
                    if (!menuHeld)
                    {
                        menuHeld = true;
                        RunUi(ToggleMenu);
                    }
                }
                else
                {
                    menuHeld = false;
                }

                return;
            }
            if (killKey != Keys.None && key == killKey)
            {
                if (down)
                    KillNow();

                return;
            }
            if (hideKey != Keys.None && key == hideKey)
            {
                if (down)
                {
                    if (!hideHeld)
                    {
                        hideHeld = true;
                        RunUi(ToggleTaskbarVisibility);
                    }
                }
                else
                {
                    hideHeld = false;
                }

                return;
            }

            bool movementKey = IsMovementInputKey(key);
            bool boundKey = IsBoundKey(key);
            if (!boundKey && !movementKey)
                return;
            if (onlyInFortnite)
                gameFocused = QueryGameFocus();

            bool canTriggerSprint = !onlyInFortnite || gameFocused;
            bool buildPieceReleased = TrackBuildPieceForSprint(key, down);
            bool manualPlaceBuildReleased = false;
            if (build.BuildKey != Keys.None && key == build.BuildKey)
            {
                if (down)
                    sprintArmed = true;
                else
                    manualPlaceBuildReleased = true;
            }

            if (movementKey)
                TrackMovementInput(key, down);

            HandleWalk(key, down);
            if (!down)
                HandleReleaseAlways(key);

            if (onlyInFortnite && !gameFocused)
                return;

            if (!boundKey)
                return;
            for (int i = 0; i < drags.Length; i++)
            {
                DragMacro d = drags[i];

                if (d.ActionKey == Keys.None || key != d.ActionKey)
                    continue;

                if (down)
                {
                    long now = Stopwatch.GetTimestamp();

                    if (d.ActionHeld && !IsMouseKey(key))
                    {
                        bool stale = now - d.LastActionDownTicks > StaleRepeatTicks;
                        d.LastActionDownTicks = now;

                        if (!stale || (GetAsyncKeyState((int)key) & 0x8000) != 0)
                            continue;
                    }

                    d.LastActionDownTicks = now;
                    d.ActionHeld = true;

                    if (d.Enabled)
                        Post(CmdPress, d.Id);
                }
                else
                {
                    if (d.ActionHeld)
                    {
                        d.ActionHeld = false;

                        if (d.Enabled)
                            Post(CmdRelease, d.Id);
                    }
                }
            }
            for (int i = 0; i < autos.Length; i++)
            {
                AutoEdit a = autos[i];

                if (a.TriggerKey == Keys.None || key != a.TriggerKey)
                    continue;

                if (down)
                {
                    long now = Stopwatch.GetTimestamp();

                    if (a.Held && !IsMouseKey(key))
                    {
                        bool stale = now - a.LastDownTicks > StaleRepeatTicks;
                        a.LastDownTicks = now;

                        if (!stale || (GetAsyncKeyState((int)key) & 0x8000) != 0)
                            continue;
                    }

                    a.LastDownTicks = now;
                    a.Held = true;

                    if (a.Enabled)
                        Post(CmdAutoPress, a.Id);
                }
                else if (a.Held)
                {
                    a.Held = false;

                    if (a.Enabled)
                        Post(CmdAutoRelease, a.Id);
                }
            }

            for (int i = 0; i < extras.Length; i++)
            {
                PostAction pa = extras[i];

                if (pa.ToggleKey != Keys.None && key == pa.ToggleKey)
                {
                    if (down)
                    {
                        if (!pa.ToggleHeld)
                        {
                            pa.ToggleHeld = true;
                            SetExtraEnabled(pa, !pa.Enabled);
                        }
                    }
                    else
                    {
                        pa.ToggleHeld = false;
                    }
                }
            }

            if (build.Enabled)
            {
                for (int i = 0; i < BuildMacro.Pieces; i++)
                {
                    if (build.PieceKeys[i] != Keys.None && key == build.PieceKeys[i])
                    {
                        if (down)
                        {
                            long now = Stopwatch.GetTimestamp();

                            if (build.Held[i] && !IsMouseKey(key))
                            {
                                bool stale = now - build.LastDownTicks[i] > StaleRepeatTicks;
                                build.LastDownTicks[i] = now;

                                if (!stale || (GetAsyncKeyState((int)key) & 0x8000) != 0)
                                    continue;
                            }

                            build.LastDownTicks[i] = now;
                            build.Held[i] = true;

                            Post(CmdBuildPress);
                        }
                        else
                        {
                            if (build.Held[i])
                            {
                                build.Held[i] = false;

                                if (!AnyPieceHeld())
                                    Post(CmdBuildRelease);
                            }
                        }
                    }
                }
            }
            if ((buildPieceReleased || manualPlaceBuildReleased) && canTriggerSprint && AnyMovementInputHeld())
                TriggerSprintIfArmed();
        }

        private void Post(byte type, byte prof = 0)
        {
            long t = Stopwatch.GetTimestamp();

            Cmd c = new Cmd
            {
                type = type,
                prof = prof,
                time = t
            };

            inbox.Enqueue(c);

            if (senderWaiting)
                wake.Set();
        }

        private static INPUT[] BuildInputDownSeq(Keys key)
        {
            if (key == Keys.None)
                return new INPUT[0];

            if (IsMouseKey(key))
            {
                INPUT input = new INPUT { type = INPUT_MOUSE };
                input.U.mi.dwExtraInfo = MacroMouseMarkerPtr;

                switch (key)
                {
                    case Keys.LButton:
                        input.U.mi.dwFlags = 0x0002;
                        break;

                    case Keys.RButton:
                        input.U.mi.dwFlags = 0x0008;
                        break;

                    case Keys.MButton:
                        input.U.mi.dwFlags = 0x0020;
                        break;

                    case Keys.XButton1:
                        input.U.mi.dwFlags = 0x0080;
                        input.U.mi.mouseData = XBUTTON1;
                        break;

                    case Keys.XButton2:
                        input.U.mi.dwFlags = 0x0080;
                        input.U.mi.mouseData = XBUTTON2;
                        break;
                }

                return new[] { input };
            }

            uint vk = (uint)key;
            uint scan = MapVirtualKey(vk, 0);

            INPUT kInput = new INPUT { type = INPUT_KEYBOARD };
            kInput.U.ki.wVk = (ushort)vk;
            kInput.U.ki.wScan = (ushort)scan;
            kInput.U.ki.dwFlags = KEYEVENTF_SCANCODE;

            if (IsExtendedKey(key))
                kInput.U.ki.dwFlags |= KEYEVENTF_EXTENDEDKEY;

            return new[] { kInput };
        }

        private static INPUT[] BuildInputUpSeq(Keys key)
        {
            if (key == Keys.None)
                return new INPUT[0];

            if (IsMouseKey(key))
            {
                INPUT input = new INPUT { type = INPUT_MOUSE };
                input.U.mi.dwExtraInfo = MacroMouseMarkerPtr;

                switch (key)
                {
                    case Keys.LButton:
                        input.U.mi.dwFlags = 0x0004;
                        break;

                    case Keys.RButton:
                        input.U.mi.dwFlags = 0x0010;
                        break;

                    case Keys.MButton:
                        input.U.mi.dwFlags = 0x0040;
                        break;

                    case Keys.XButton1:
                        input.U.mi.dwFlags = 0x0100;
                        input.U.mi.mouseData = XBUTTON1;
                        break;

                    case Keys.XButton2:
                        input.U.mi.dwFlags = 0x0100;
                        input.U.mi.mouseData = XBUTTON2;
                        break;
                }

                return new[] { input };
            }

            uint vk = (uint)key;
            uint scan = MapVirtualKey(vk, 0);

            INPUT kInput = new INPUT { type = INPUT_KEYBOARD };
            kInput.U.ki.wVk = (ushort)vk;
            kInput.U.ki.wScan = (ushort)scan;
            kInput.U.ki.dwFlags = KEYEVENTF_SCANCODE | KEYEVENTF_KEYUP;

            if (IsExtendedKey(key))
                kInput.U.ki.dwFlags |= KEYEVENTF_EXTENDEDKEY;

            return new[] { kInput };
        }

        private static INPUT[] BuildInputSeq(Keys key)
        {
            INPUT[] down = BuildInputDownSeq(key);
            INPUT[] up = BuildInputUpSeq(key);

            return Concat(down, up, null);
        }

        private static bool IsExtendedKey(Keys key)
        {
            switch (key)
            {
                case Keys.Insert:
                case Keys.Delete:
                case Keys.Home:
                case Keys.End:
                case Keys.PageUp:
                case Keys.PageDown:
                case Keys.Left:
                case Keys.Right:
                case Keys.Up:
                case Keys.Down:
                case Keys.NumLock:
                case Keys.PrintScreen:
                case Keys.Divide:
                    return true;

                default:
                    return false;
            }
        }

        private void Emit(INPUT[]? inputs)
        {
            if (inputs == null || inputs.Length == 0)
                return;
            List<INPUT>? adjusted = null;
            for (int i = 0; i < inputs.Length; i++)
            {
                if (TryGetRestoreMouseDown(inputs[i], out INPUT downInput))
                {
                    adjusted ??= new List<INPUT>(inputs.Length + 2);
                    for (int j = 0; j < i; j++)
                        adjusted.Add(inputs[j]);

                    adjusted.Add(inputs[i]);
                    adjusted.Add(downInput);
                    for (int j = i + 1; j < inputs.Length; j++)
                    {
                        if (TryGetRestoreMouseDown(inputs[j], out INPUT nextDownInput))
                        {
                            adjusted.Add(inputs[j]);
                            adjusted.Add(nextDownInput);
                        }
                        else
                        {
                            adjusted.Add(inputs[j]);
                        }
                    }
                    break;
                }
            }

            if (adjusted == null)
                SendInput((uint)inputs.Length, inputs, InputSize);
            else
                SendInput((uint)adjusted.Count, adjusted.ToArray(), InputSize);
        }

        private void TrackPhysicalMouseButton(Keys key, bool down)
        {
            int mask = key switch
            {
                Keys.LButton => 1 << 0,
                Keys.RButton => 1 << 1,
                Keys.MButton => 1 << 2,
                Keys.XButton1 => 1 << 3,
                Keys.XButton2 => 1 << 4,
                _ => 0
            };

            if (mask == 0)
                return;

            if (down)
                Interlocked.Or(ref physicalMouseButtons, mask);
            else
                Interlocked.And(ref physicalMouseButtons, ~mask);
        }

        private bool TryGetRestoreMouseDown(INPUT input, out INPUT downInput)
        {
            downInput = input;
            if (input.type != INPUT_MOUSE)
                return false;

            int mask;
            uint downFlag;
            switch (input.U.mi.dwFlags)
            {
                case 0x0004: mask = 1 << 0; downFlag = 0x0002; break;
                case 0x0010: mask = 1 << 1; downFlag = 0x0008; break;
                case 0x0040: mask = 1 << 2; downFlag = 0x0020; break;
                case 0x0100:
                    if (input.U.mi.mouseData == XBUTTON1)
                    {
                        mask = 1 << 3;
                        downFlag = 0x0080;
                    }
                    else if (input.U.mi.mouseData == XBUTTON2)
                    {
                        mask = 1 << 4;
                        downFlag = 0x0080;
                    }
                    else
                    {
                        return false;
                    }
                    break;
                default:
                    return false;
            }

            if ((Volatile.Read(ref physicalMouseButtons) & mask) == 0)
                return false;

            downInput.U.mi.dwFlags = downFlag;
            return true;
        }

        private void Schedule(long due, byte kind, byte prof)
        {
            timeline.Add(new Sched
            {
                due = due,
                kind = kind,
                prof = prof,
                order = timelineOrder++
            });
        }

        private void SortTimeline()
        {
            timeline.Sort((a, b) =>
            {
                int c = a.due.CompareTo(b.due);
                return c != 0 ? c : a.order.CompareTo(b.order);
            });
        }
        private void ReleaseBuildNow()
        {
            if (!buildDown)
                return;

            buildDown = false;

            if (!ghostDown)
                Emit(activeBuildUpSeq);
        }
        private void ProcessCmd(Cmd c, long now)
        {
            lastActivity = now;

            if (c.type == CmdPress)
            {
                long delayTicks = (long)Math.Ceiling(
                    (baseDelayMs + DragDelayMs()) * (Stopwatch.Frequency / 1000.0));

                Schedule(c.time + delayTicks, K_ConfirmDown, c.prof);
                SortTimeline();
            }
            else if (c.type == CmdRelease)
            {
                DragMacro d = drags[c.prof];
                for (int i = timeline.Count - 1; i >= 0; i--)
                {
                    if (timeline[i].prof == c.prof && timeline[i].kind == K_ConfirmDown)
                        timeline.RemoveAt(i);
                }

                if (d.ConfirmDown)
                {
                    d.ConfirmDown = false;
                    INPUT[] seq = CollectExtras(d.ActiveConfirmUp, c.prof, now);

                    Emit(seq);
                }
            }
            else if (c.type == CmdSprint)
            {
                PostAction sprint = extras[1];
                if (!sprint.Enabled || sprint.Key == Keys.None || sprint.Seq == null || sprint.Seq.Length == 0)
                    return;

                if (sprint.DelayMs <= 0)
                {
                    Emit(sprint.Seq);
                }
                else
                {
                    long delayTicks = (long)(sprint.DelayMs * (Stopwatch.Frequency / 1000.0));
                    Schedule(now + delayTicks, sprint.Kind, 0);
                    SortTimeline();
                }
            }
            else if (c.type == CmdAutoPress)
            {
                AutoEdit a = autos[c.prof];
                DragMacro dd = drags[0];

                long h = (long)(DragDelayMs() * (Stopwatch.Frequency / 1000.0));
                if (h < 1) h = 1;

                long t0 = c.time + (long)(baseDelayMs * (Stopwatch.Frequency / 1000.0));

                a.Cycled = false;

                if (a.IsDouble)
                {
                    Schedule(t0, K_AutoCycle, c.prof);
                }
                else
                {
                    long t = t0;
                    bool sendEdit = dd.ActionKey != Keys.None && a.TriggerKey != dd.ActionKey;

                    if (sendEdit)
                    {
                        Schedule(t, K_AutoEditDown, c.prof);
                        Schedule(t + h, K_AutoEditUp, c.prof);
                    }

                    t += h;

                    Schedule(t, K_AutoConfirmDown, c.prof);
                    Schedule(t + h, K_AutoConfirmUp, c.prof);
                }

                SortTimeline();
            }
            else if (c.type == CmdAutoRelease)
            {
                AutoEdit a = autos[c.prof];
                DragMacro dd = drags[0];
                if (a.IsDouble || !a.Enabled)
                {
                    for (int i = timeline.Count - 1; i >= 0; i--)
                    {
                        if (timeline[i].prof == c.prof &&
                            timeline[i].kind >= K_AutoEditDown && timeline[i].kind <= K_AutoCycle)
                            timeline.RemoveAt(i);
                    }

                    INPUT[]? seq = null;

                    if (a.EditDown)
                    {
                        a.EditDown = false;
                        seq = Concat(seq, dd.SeqEditUp, null);
                    }

                    if (a.ConfirmDown)
                    {
                        a.ConfirmDown = false;
                        seq = Concat(seq, dd.SeqConfirmUp, null);
                    }

                    if (a.IsDouble && a.Cycled)
                    {
                        a.Cycled = false;
                        seq = CollectExtras(seq, c.prof, now);
                    }

                    Emit(seq);
                }
            }
            else if (c.type == CmdScrollReset)
            {
                if (!resetScrollEnabled || resetScrollKey == Keys.None)
                    return;
                if (scrollPending >= MaxScrollQueue)
                    return;

                long step = (long)Math.Ceiling(DragDelayMs() * (Stopwatch.Frequency / 1000.0));
                if (step < 1) step = 1;
                long start = Math.Max(c.time, scrollNextFree);

                Schedule(start, K_ScrollEditDown, 0);
                Schedule(start + step, K_ScrollEditUp, 0);
                Schedule(start + 2 * step, K_ScrollResetDown, 0);
                Schedule(start + 3 * step, K_ScrollResetUp, 0);
                SortTimeline();

                scrollNextFree = start + 4 * step;
                scrollPending++;
            }
            else if (c.type == CmdScrollCancel)
            {
                CancelScrollReset();
            }
            else if (c.type == CmdBuildPress)
            {
                for (int i = timeline.Count - 1; i >= 0; i--)
                {
                    if (timeline[i].kind == K_BuildUp)
                        timeline.RemoveAt(i);
                }

                if (build.DelayMs <= 0)
                {
                    if (!buildDown)
                    {
                        activeBuildUpSeq = build.UpSeq ?? Array.Empty<INPUT>();
                        if (!ghostDown && build.DownSeq != null)
                            Emit(build.DownSeq);
                        buildDown = true;
                        buildDownStartedTicks = now;
                    }
                }
                else
                {
                    long delayTicks = (long)(build.DelayMs * (Stopwatch.Frequency / 1000.0));
                    Schedule(now + delayTicks, K_BuildDown, 0);
                    SortTimeline();
                }
            }
            else if (c.type == CmdBuildRelease)
            {
                for (int i = timeline.Count - 1; i >= 0; i--)
                {
                    if (timeline[i].kind == K_BuildDown)
                        timeline.RemoveAt(i);
                }

                if (buildDown)
                {
                    long minHold = (long)Math.Ceiling(DragDelayMs() * (Stopwatch.Frequency / 1000.0));
                    long due = buildDownStartedTicks + minHold;

                    if (now < due)
                    {
                        Schedule(due, K_BuildUp, 0);
                        SortTimeline();
                    }
                    else
                    {
                        ReleaseBuildNow();
                    }
                }
            }
        }
        private void ExecuteSched(Sched head, long curr)
        {
            byte prof = head.prof;
            DragMacro? d = prof < drags.Length ? drags[prof] : null;

            switch (head.kind)
            {
                case K_ConfirmDown:
                    if (d != null && d.Enabled && d.ActionHeld)
                    {
                        d.ActiveConfirmUp = d.SeqConfirmUp;
                        d.ConfirmDown = true;
                        Emit(d.SeqConfirmDown);
                    }
                    break;

                case K_BuildDown:
                    if (!buildDown)
                    {
                        activeBuildUpSeq = build.UpSeq ?? Array.Empty<INPUT>();
                        if (!ghostDown && build.DownSeq != null)
                            Emit(build.DownSeq);
                        buildDown = true;
                        buildDownStartedTicks = curr;
                    }
                    break;

                case K_BuildUp:
                    if (buildDown && !AnyPieceHeld())
                        ReleaseBuildNow();
                    break;

                case K_ScrollEditDown:
                    if (resetScrollEnabled && drags[0].SeqEditDown.Length > 0)
                    {
                        scrollEditUpSeq = drags[0].SeqEditUp;
                        scrollEditDown = true;
                        Emit(drags[0].SeqEditDown);
                    }
                    break;

                case K_ScrollEditUp:
                    if (scrollEditDown)
                    {
                        scrollEditDown = false;
                        Emit(scrollEditUpSeq);
                    }
                    break;

                case K_ScrollResetDown:
                    if (resetScrollEnabled && resetScrollDownSeq.Length > 0)
                    {
                        scrollResetUpSeq = resetScrollUpSeq;
                        scrollResetDown = true;
                        Emit(resetScrollDownSeq);
                    }
                    break;

                case K_ScrollResetUp:
                    if (scrollResetDown)
                    {
                        scrollResetDown = false;
                        Emit(scrollResetUpSeq);
                    }

                    if (scrollPending > 0)
                        scrollPending--;
                    break;

                case K_AutoEditDown:
                case K_AutoEditUp:
                case K_AutoConfirmDown:
                case K_AutoConfirmUp:
                case K_AutoCycle:
                    ExecuteAuto(head, curr);
                    break;

                default:
                    if (head.kind >= K_ExtraBase && head.kind < K_AutoEditDown)
                    {
                        int xi = head.kind - K_ExtraBase;

                        if (xi < extras.Length && extras[xi].Enabled && extras[xi].Seq != null)
                            Emit(extras[xi].Seq);
                    }
                    break;
            }
        }

        private void SenderLoop()
        {
            while (!stopping)
            {
                try
                {
                    SenderLoopCore();
                }
                catch (Exception ex)
                {
                    LogError(ex);
                    Thread.Sleep(20);
                }
            }
        }

        private void SenderLoopCore()
        {
            IntPtr mmcss = EnterGameScheduling();

            while (!stopping)
            {
                if (!inbox.IsEmpty)
                {
                    lock (sendLock)
                    {
                        while (inbox.TryDequeue(out Cmd c))
                            ProcessCmd(c, Stopwatch.GetTimestamp());
                    }
                }
                while (timeline.Count > 0)
                {
                    bool empty = false;
                    bool executed = false;
                    long remainingTicks = 0;

                    lock (sendLock)
                    {
                        if (timeline.Count == 0)
                        {
                            empty = true;
                        }
                        else
                        {
                            Sched head = timeline[0];
                            long curr = Stopwatch.GetTimestamp();

                            remainingTicks = head.due - curr;

                            if (remainingTicks <= 0)
                            {
                                timeline.RemoveAt(0);
                                ExecuteSched(head, curr);
                                executed = true;
                            }
                        }
                    }

                    if (empty)
                        break;

                    if (executed)
                        continue;

                    double remainingMs = remainingTicks * 1000.0 / Stopwatch.Frequency;

                    if (remainingMs > DeadlineSpinMs)
                    {
                        int sleepMs = (int)(remainingMs - DeadlineSpinMs);

                        if (sleepMs > 0)
                        {
                            senderWaiting = true;
                            Thread.MemoryBarrier();

                            if (inbox.IsEmpty)
                                wake.WaitOne(sleepMs);

                            senderWaiting = false;
                        }

                        break;
                    }

                    Thread.SpinWait(10);
                }
                if (inbox.IsEmpty && timeline.Count == 0)
                {
                    double idleMs = (Stopwatch.GetTimestamp() - lastActivity) * 1000.0 / Stopwatch.Frequency;
                    int warmMs = hotWhileActive ? RapidWarmMs : spinWindowMs;

                    senderWaiting = true;
                    Thread.MemoryBarrier();

                    if (inbox.IsEmpty && timeline.Count == 0)
                    {
                        if (idleMs >= warmMs)
                        {
                            wake.WaitOne();
                        }
                        else
                        {
                            int remainingMs = Math.Max(1, (int)Math.Ceiling(warmMs - idleMs));
                            wake.WaitOne(remainingMs);
                        }
                    }

                    senderWaiting = false;
                }
            }

            LeaveGameScheduling(mmcss);
        }

        protected override void OnFormClosing(FormClosingEventArgs e)
        {
            SaveSettings();
            stopping = true;

            wake.Set();

            fortniteExitTimer.Stop();

            if (fxTimer != null)
                fxTimer.Stop();
            try
            {
                if (Monitor.TryEnter(sendLock, 100))
                {
                    try
                    {
                        if (buildDown || ghostDown)
                            Emit(buildDown ? activeBuildUpSeq : activeGhostUp);

                        ReleaseScrollKeys();

                        buildDown = false;
                        ghostDown = false;
                    }
                    finally
                    {
                        Monitor.Exit(sendLock);
                    }
                }
            }
            catch
            {
            }

            if (tray != null)
            {
                tray.Visible = false;
                tray.Dispose();
                tray = null!;
            }

            if (hookThreadId != 0)
                PostThreadMessage(hookThreadId, WM_QUIT, IntPtr.Zero, IntPtr.Zero);

            base.OnFormClosing(e);
        }

        protected override void OnFormClosed(FormClosedEventArgs e)
        {
            try { timeEndPeriod(1); } catch { }
            base.OnFormClosed(e);
        }
    }
}
