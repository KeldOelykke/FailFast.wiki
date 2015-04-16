[ByteLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		byte valueA = -123;
		byte valueB = 123;
		try
		{
			if(checker.isByteLessOrEquals(this, valueA, valueB))
			{
				failer.failByteLessOrEquals(this, "valueA", "valueB");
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
	public void testComparableLessFailMessage() {
		byte valueA = 123;
		byte valueB = 124;
		try
		{
			if(checker.isByteLessOrEquals(this, valueA, valueB))
			{
				failer.failByteLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		byte valueA = 124;
		byte valueB = 124;
		try
		{
			if(checker.isByteLessOrEquals(this, valueA, valueB))
			{
				failer.failByteLessOrEquals(this, "valueA", "valueB");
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
	public void testComparableEqualsFailMessage() {
		byte valueA = -124;
		byte valueB = -124;
		try
		{
			if(checker.isByteLessOrEquals(this, valueA, valueB))
			{
				failer.failByteLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessOrEqualsNoFail() {
		byte valueA = 124;
		byte valueB = 123;
		if(checker.isByteLessOrEquals(this, valueA, valueB))
		{
			failer.failByteLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteLessOrEqualsTest.testComparableEqualsFailNoMessage: Byte 'valueA'(124) is less than or equal to Byte 'valueB'(124).*

*ByteLessOrEqualsTest.testComparableLessFailMessage: Byte 'valueA'(123) is less than or equal to Byte 'valueB'(124). Extra info goes here.*

*ByteLessOrEqualsTest.testComparableEqualsFailMessage: Byte 'valueA'(-124) is less than or equal to Byte 'valueB'(-124). Extra info goes here.*

*ByteLessOrEqualsTest.testComparableLessFailNoMessage: Byte 'valueA'(-123) is less than or equal to Byte 'valueB'(123).*
