[DoubleEqualsAlmostTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleEqualsAlmostTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostFailNoMessage() {
		double valueA = 0.123f;
		double valueB = valueA;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostFailMessage() {
		double valueA = 0.1234f;
		double valueB = valueA;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testDoubleEqualsAlmostNoFail() {
		double valueA = 0.1241d;
		double valueB = 0.123f;
		if(checker.isDoubleEqualsAlmost(this, valueA, valueB))
		{
			failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - method override cases
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostOverrideFailNoMessage() {
		double valueA = 0.121d;
		double valueB = 0.12d;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB, 0.0011d))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostOverrideFailMessage() {
		double valueA = 0.11d;
		double valueB = 0.1d;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB, 0.011d))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testDoubleEqualsAlmostOverrideNoFail() {
		double valueA = 0.1234f;
		double valueB = -0.123f;
		if(checker.isDoubleEqualsAlmost(this, valueA, valueB, 0.2d))
		{
			failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testDoubleEqualsAlmostOverrideNoFailTiny() {
		double valueA = (double) Math.pow(1, -10);
		double valueB = (double)(0.9 * Math.pow(1, -10));
		if(checker.isDoubleEqualsAlmost(this, valueA, valueB, (double)(0.09 * Math.pow(1, -10))))
		{
			failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostOverrideFailTiny() {
		double valueA = (double) Math.pow(1, -10);
		double valueB = (double)(0.9 * Math.pow(1, -10));
		if(checker.isDoubleEqualsAlmost(this, valueA, valueB, (double)(0.11 * Math.pow(1, -10))))
		{
			failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testDoubleEqualsAlmostOverrideNoFailHuge() {
		double valueA = (double) Math.pow(1, 10);
		double valueB = (double)(0.9 * Math.pow(1, 10));
		if(checker.isDoubleEqualsAlmost(this, valueA, valueB, (double)(0.09 * Math.pow(1, 10))))
		{
			failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostOverrideFailHuge() {
		double valueA = (double) Math.pow(1, 10);
		double valueB = (double)(0.9 * Math.pow(1, 10));
		if(checker.isDoubleEqualsAlmost(this, valueA, valueB, (double)(0.11 * Math.pow(1, 10))))
		{
			failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	// 5th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostFailZeroVsZero() {
		double valueA = 0f;
		double valueB = valueA;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostFailAlmostZeroVsZero() {
		double valueA = 0.00001d;
		double valueB = 0f;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleEqualsAlmostFailMinusAlmostZeroVsZero() {
		double valueA = -0.00001d;
		double valueB = 0f;
		try
		{
			if(checker.isDoubleEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostOverrideFailMessage: Double 'valueA'(0.11) is equal or almost equal to Double 'valueB'(0.1) - it is within range [0.09899989000000001;0.12100011]. Extra info goes here.*

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostOverrideFailNoMessage: Double 'valueA'(0.121) is equal or almost equal to Double 'valueB'(0.12) - it is within range [0.11989987899999999;0.12210012099999999].*

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostFailMessage: Double 'valueA'(0.1234000027179718) is equal or almost equal to Double 'valueB'(0.1234000027179718) - it is within range [0.12338987931796909;0.1234101261179745]. Extra info goes here.*

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostFailNoMessage: Double 'valueA'(0.12300000339746475) is equal or almost equal to Double 'valueB'(0.12300000339746475) - it is within range [0.12298988039746135;0.12301012639746814].*

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostFailAlmostZeroVsZero: Double 'valueA'(1.0E-5) is equal or almost equal to Double 'valueB'(0.0) - it is within range [-1.0000000000699553E-11;2.000001E-5]. Extra info goes here.*

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostFailMinusAlmostZeroVsZero: Double 'valueA'(-1.0E-5) is equal or almost equal to Double 'valueB'(0.0) - it is within range [-2.000001E-5;1.0000000000699553E-11]. Extra info goes here.*

*DoubleEqualsAlmostTest.testDoubleEqualsAlmostFailZeroVsZero: Double 'valueA'(0.0) is equal or almost equal to Double 'valueB'(0.0) - it is within range [-1.0E-5;1.0E-5].*
