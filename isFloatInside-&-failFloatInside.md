[FloatInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		float valueA = 0.123f;
		float valueMin = 0.122f;
		float valueMax = 0.124f;
		try
		{
			if(checker.isFloatInside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatInside(this, "valueA");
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
	public void testComparableInsideFailMessage() {
		float valueA = 0.123f;
		float valueMin = 0.124f;
		float valueMax = 0.122f;
		try
		{
			if(checker.isFloatInside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatInside(this, "valueA", "Extra info goes here");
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
	public void testComparableInsideNoFail() {
		float valueA = 0.1241f;
		float valueMin = 0.123f;
		float valueMax = 0.124f;
		if(checker.isFloatInside(this, valueA, valueMin, valueMax))
		{
			failer.failFloatInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		float valueA = Float.MIN_VALUE;
		float valueMin = valueA;
		float valueMax = valueA;
		try
		{
			if(checker.isFloatInside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatInside(this, "valueA");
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
	public void testComparableInsideFailComparableMax() {
		float valueA = Float.MAX_VALUE;
		float valueMin = valueA;
		float valueMax = valueA;
		try
		{
			if(checker.isFloatInside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatInside(this, "valueA", "Extra info goes here");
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
	public void testComparableInsideNoFailMinusZeroVsZero() {
		float valueA = -0f;
		float valueMin = 0f;
		float valueMax = 0f;
		{
			if(checker.isFloatInside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatInside(this, "valueA", "Extra info goes here");
			}
		}
		assertTrue("Expected to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatInsideTest.testComparableInsideFailNoMessage: Float 'valueA'(0.123) is inside Float range [0.122;0.124].*

*FloatInsideTest.testComparableInsideFailComparableMax: Float 'valueA'(3.4028235E38) is inside Float range [3.4028235E38;3.4028235E38]. Extra info goes here.*

*FloatInsideTest.testComparableInsideFailComparableMin: Float 'valueA'(1.4E-45) is inside Float range [1.4E-45;1.4E-45].*

*FloatInsideTest.testComparableInsideFailMessage: Float 'valueA'(0.123) is inside Float range [0.124;0.122]. Extra info goes here.*